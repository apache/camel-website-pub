# Camel Kamelets Documentation Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of Camel Kamelets documentation pages.

# Kamelet Catalog

## User guide

A Kamelet is a ready-made piece of a route that reads from a system, writes to one, or changes the message. Read [Using Kamelets](using.md) for how to use one in a route, set its options, and add what it needs to your project.

## Kamelet specification

Kamelets were originally born for Kubernetes and they have eventually moved to be used as Camel core resources. Its specification is a [Kubernetes CRD specification](apis/spec.md). You can use it in your project by using Maven dependency `org.apache.camel.kamelets:camel-kamelets-crds`.

## Development guide

Kamelets are extensible components. Look at the guide and learn [how to develop a new Kamelet](development.md), [how to document it](documenting.md) for people and AI assistants that do not know Camel, and [how to test it](testing.md).

To see several Kamelets work together, read how to [ask questions about your own documents](ask-your-documents.md) with Elasticsearch and an AI model.

## Compatibility Matrix

Compatibility between Kamelets catalog and Camel core    
| Camel-Kamelets Version | Using Camel Version | LTS Until | Branch |
| --- | --- | --- | --- |
| [Next (Pre-release)](index.md) | [4.8.0](../../components/next/index.md) |  | [main](https://github.com/apache/camel-kamelets) |
| [4.22.x](../4.22.x/index.md) | [4.22.0](../../components/4.22.x/index.md) |  | [4.22.x](https://github.com/apache/camel-kamelets/tree/4.22.x) |
| [4.18.x (LTS)](../4.18.x/index.md) | [4.18.0](../../components/4.18.x/index.md) |  | [4.18.x](https://github.com/apache/camel-kamelets/tree/4.18.x) |

This page contains the default Apache Camel Kamelets catalog.

Consult the [user guide](using.md) for information about how to use these.

**We love contributions for this catalog**: you can follow the Kamelets Developer Guide for information on how to create new Kamelets and contribute them to the official [github.com/apache/camel-kamelets](https://github.com/apache/camel-kamelets/) repository.

[Ask questions about your own documents](ask-your-documents.md)

[Camel Kamelets API](apis/spec.md)

[Camel Kamelets API](apis/spec.md)

[Documenting a Kamelet](documenting.md)

 [![ai tool source](_images/kamelets/ai-tool-source.svg) AI Tool Source](ai-tool-source.md)

 [![avro deserialize action](_images/kamelets/avro-deserialize-action.svg) Avro Deserialize Action](avro-deserialize-action.md)

 [![avro serialize action](_images/kamelets/avro-serialize-action.svg) Avro Serialize Action](avro-serialize-action.md)

 [![aws bedrock agent runtime sink](_images/kamelets/aws-bedrock-agent-runtime-sink.svg) AWS Bedrock Agent Runtime Sink](aws-bedrock-agent-runtime-sink.md)

 [![aws bedrock agent sink](_images/kamelets/aws-bedrock-agent-sink.svg) AWS Bedrock Agent Sink](aws-bedrock-agent-sink.md)

 [![aws bedrock text sink](_images/kamelets/aws-bedrock-text-sink.svg) AWS Bedrock Text Sink](aws-bedrock-text-sink.md)

 [![aws cloudtrail source](_images/kamelets/aws-cloudtrail-source.svg) AWS Cloudtrail Source](aws-cloudtrail-source.md)

 [![aws cloudwatch sink](_images/kamelets/aws-cloudwatch-sink.svg) AWS CloudWatch Metrics Sink](aws-cloudwatch-sink.md)

 [![aws comprehend sink](_images/kamelets/aws-comprehend-sink.svg) AWS Comprehend Sink](aws-comprehend-sink.md)

 [![aws ddb sink](_images/kamelets/aws-ddb-sink.svg) AWS DynamoDB Sink](aws-ddb-sink.md)

 [![aws ddb streams source](_images/kamelets/aws-ddb-streams-source.svg) AWS DynamoDB Streams Source](aws-ddb-streams-source.md)

 [![aws ec2 sink](_images/kamelets/aws-ec2-sink.svg) AWS EC2 Sink](aws-ec2-sink.md)

 [![aws eventbridge sink](_images/kamelets/aws-eventbridge-sink.svg) AWS Eventbridge Sink](aws-eventbridge-sink.md)

 [![aws eventbridge source](_images/kamelets/aws-eventbridge-source.svg) AWS Eventbridge Source](aws-eventbridge-source.md)

 [![aws kinesis firehose sink](_images/kamelets/aws-kinesis-firehose-sink.svg) AWS Kinesis Firehose Sink](aws-kinesis-firehose-sink.md)

 [![aws kinesis sink](_images/kamelets/aws-kinesis-sink.svg) AWS Kinesis Sink](aws-kinesis-sink.md)

 [![aws kinesis source](_images/kamelets/aws-kinesis-source.svg) AWS Kinesis Source](aws-kinesis-source.md)

 [![aws lambda sink](_images/kamelets/aws-lambda-sink.svg) AWS Lambda Sink](aws-lambda-sink.md)

 [![aws polly sink](_images/kamelets/aws-polly-sink.svg) AWS Polly Sink](aws-polly-sink.md)

 [![aws redshift sink](_images/kamelets/aws-redshift-sink.svg) AWS Redshift Sink](aws-redshift-sink.md)

 [![aws redshift source](_images/kamelets/aws-redshift-source.svg) AWS Redshift Source](aws-redshift-source.md)

 [![aws s3 event based source](_images/kamelets/aws-s3-event-based-source.svg) AWS S3 Event Based Source](aws-s3-event-based-source.md)

 [![aws s3 sink](_images/kamelets/aws-s3-sink.svg) AWS S3 Sink](aws-s3-sink.md)

 [![aws s3 source](_images/kamelets/aws-s3-source.svg) AWS S3 Source](aws-s3-source.md)

 [![aws s3 streaming upload sink](_images/kamelets/aws-s3-streaming-upload-sink.svg) AWS S3 Streaming upload Sink](aws-s3-streaming-upload-sink.md)

 [![aws secrets manager sink](_images/kamelets/aws-secrets-manager-sink.svg) AWS Secrets Manager Sink](aws-secrets-manager-sink.md)

 [![aws ses sink](_images/kamelets/aws-ses-sink.svg) AWS SES Sink](aws-ses-sink.md)

 [![aws sns fifo sink](_images/kamelets/aws-sns-fifo-sink.svg) AWS SNS FIFO Sink](aws-sns-fifo-sink.md)

 [![aws sns sink](_images/kamelets/aws-sns-sink.svg) AWS SNS Sink](aws-sns-sink.md)

 [![aws sqs batch sink](_images/kamelets/aws-sqs-batch-sink.svg) AWS SQS Batch Sink](aws-sqs-batch-sink.md)

 [![aws sqs fifo sink](_images/kamelets/aws-sqs-fifo-sink.svg) AWS SQS FIFO Sink](aws-sqs-fifo-sink.md)

 [![aws sqs sink](_images/kamelets/aws-sqs-sink.svg) AWS SQS Sink](aws-sqs-sink.md)

 [![aws sqs source](_images/kamelets/aws-sqs-source.svg) AWS SQS Source](aws-sqs-source.md)

 [![aws timestream query sink](_images/kamelets/aws-timestream-query-sink.svg) AWS Timestream Query Sink](aws-timestream-query-sink.md)

 [![aws translate action](_images/kamelets/aws-translate-action.svg) AWS Translate Action](aws-translate-action.md)

 [![azure cosmosdb sink](_images/kamelets/azure-cosmosdb-sink.svg) Azure CosmosDB Sink](azure-cosmosdb-sink.md)

 [![azure cosmosdb source](_images/kamelets/azure-cosmosdb-source.svg) Azure CosmosDB Source](azure-cosmosdb-source.md)

 [![azure eventhubs sink](_images/kamelets/azure-eventhubs-sink.svg) Azure Eventhubs Sink](azure-eventhubs-sink.md)

 [![azure eventhubs source](_images/kamelets/azure-eventhubs-source.svg) Azure Eventhubs Source](azure-eventhubs-source.md)

 [![azure functions sink](_images/kamelets/azure-functions-sink.svg) Azure Function Sink](azure-functions-sink.md)

 [![azure servicebus sink](_images/kamelets/azure-servicebus-sink.svg) Azure Servicebus Sink](azure-servicebus-sink.md)

 [![azure servicebus source](_images/kamelets/azure-servicebus-source.svg) Azure Servicebus Source](azure-servicebus-source.md)

 [![azure storage blob append sink](_images/kamelets/azure-storage-blob-append-sink.svg) Azure Storage Blob Append Sink](azure-storage-blob-append-sink.md)

 [![azure storage blob event based source](_images/kamelets/azure-storage-blob-event-based-source.svg) Azure Storage Blob Event-based Source](azure-storage-blob-event-based-source.md)

 [![azure storage blob sink](_images/kamelets/azure-storage-blob-sink.svg) Azure Storage Blob Sink](azure-storage-blob-sink.md)

 [![azure storage blob source](_images/kamelets/azure-storage-blob-source.svg) Azure Storage Blob Source](azure-storage-blob-source.md)

 [![azure storage datalake sink](_images/kamelets/azure-storage-datalake-sink.svg) Azure Storage Blob Data Lake Sink](azure-storage-datalake-sink.md)

 [![azure storage datalake source](_images/kamelets/azure-storage-datalake-source.svg) Azure Storage Blob Data Lake Source](azure-storage-datalake-source.md)

 [![azure storage files sink](_images/kamelets/azure-storage-files-sink.svg) Azure Storage Files Sink](azure-storage-files-sink.md)

 [![azure storage files source](_images/kamelets/azure-storage-files-source.svg) Azure Storage File Source](azure-storage-files-source.md)

 [![azure storage queue sink](_images/kamelets/azure-storage-queue-sink.svg) Azure Storage Queue Sink](azure-storage-queue-sink.md)

 [![azure storage queue source](_images/kamelets/azure-storage-queue-source.svg) Azure Storage Queue Source](azure-storage-queue-source.md)

 [![cassandra sink](_images/kamelets/cassandra-sink.svg) Cassandra Sink](cassandra-sink.md)

 [![ceph event based source](_images/kamelets/ceph-event-based-source.svg) Ceph Event Based Source](ceph-event-based-source.md)

 [![ceph sink](_images/kamelets/ceph-sink.svg) Ceph Sink](ceph-sink.md)

 [![ceph source](_images/kamelets/ceph-source.svg) Ceph Source](ceph-source.md)

 [![couchbase sink](_images/kamelets/couchbase-sink.svg) Couchbase Sink](couchbase-sink.md)

 [![couchbase source](_images/kamelets/couchbase-source.svg) Couchbase Source](couchbase-source.md)

 [![counter source](_images/kamelets/counter-source.svg) Counter Source](counter-source.md)

 [![cron source](_images/kamelets/cron-source.svg) Cron Source](cron-source.md)

 [![crypto decrypt action](_images/kamelets/crypto-decrypt-action.svg) Crypto Decrypt Action](crypto-decrypt-action.md)

 [![crypto encrypt action](_images/kamelets/crypto-encrypt-action.svg) Crypto Encrypt Action](crypto-encrypt-action.md)

 [![csv deserialize action](_images/kamelets/csv-deserialize-action.svg) CSV Deserialize Action](csv-deserialize-action.md)

 [![csv serialize action](_images/kamelets/csv-serialize-action.svg) CSV Serialize Action](csv-serialize-action.md)

 [![data type action](_images/kamelets/data-type-action.svg) Data Type Action](data-type-action.md)

 [![databricks sink](_images/kamelets/databricks-sink.svg) Databricks Sink](databricks-sink.md)

 [![databricks source](_images/kamelets/databricks-source.svg) Databricks Source](databricks-source.md)

 [![debezium mysql source](_images/kamelets/debezium-mysql-source.svg) Debezium MySQL Source](debezium-mysql-source.md)

 [![debezium postgresql source](_images/kamelets/debezium-postgresql-source.svg) Debezium PostgreSQL Source](debezium-postgresql-source.md)

 [![debezium sqlserver source](_images/kamelets/debezium-sqlserver-source.svg) Debezium SQL Server Source](debezium-sqlserver-source.md)

 [![delay action](_images/kamelets/delay-action.svg) Delay Action](delay-action.md)

 [![dns dig action](_images/kamelets/dns-dig-action.svg) DNS DIG Action](dns-dig-action.md)

 [![dns ip action](_images/kamelets/dns-ip-action.svg) DNS IP Action](dns-ip-action.md)

 [![dns lookup action](_images/kamelets/dns-lookup-action.svg) DNS Lookup Action](dns-lookup-action.md)

 [![docling convert action](_images/kamelets/docling-convert-action.svg) Docling Convert Action](docling-convert-action.md)

 [![drop field action](_images/kamelets/drop-field-action.svg) Drop Field Action](drop-field-action.md)

 [![drop header action](_images/kamelets/drop-header-action.svg) Drop Header Action](drop-header-action.md)

 [![drop headers action](_images/kamelets/drop-headers-action.svg) Drop Headers Action](drop-headers-action.md)

 [![elasticsearch index sink](_images/kamelets/elasticsearch-index-sink.svg) ElasticSearch Index Sink](elasticsearch-index-sink.md)

 [![elasticsearch search action](_images/kamelets/elasticsearch-search-action.svg) ElasticSearch Search Action](elasticsearch-search-action.md)

 [![exec sink](_images/kamelets/exec-sink.svg) Exec Sink](exec-sink.md)

 [![extract field action](_images/kamelets/extract-field-action.svg) Extract Field Action](extract-field-action.md)

 [![fhir sink](_images/kamelets/fhir-sink.svg) FHIR Sink](fhir-sink.md)

 [![fhir source](_images/kamelets/fhir-source.svg) FHIR Source](fhir-source.md)

 [![file watch source](_images/kamelets/file-watch-source.svg) File Watch Source](file-watch-source.md)

 [![freemarker template action](_images/kamelets/freemarker-template-action.svg) Freemarker Template Action](freemarker-template-action.md)

 [![ftp sink](_images/kamelets/ftp-sink.svg) FTP Sink](ftp-sink.md)

 [![ftp source](_images/kamelets/ftp-source.svg) FTP Source](ftp-source.md)

 [![ftps sink](_images/kamelets/ftps-sink.svg) FTPS Sink](ftps-sink.md)

 [![ftps source](_images/kamelets/ftps-source.svg) FTPS Source](ftps-source.md)

 [![github commit source](_images/kamelets/github-commit-source.svg) GitHub Commit Source](github-commit-source.md)

 [![github event source](_images/kamelets/github-event-source.svg) GitHub Event Source](github-event-source.md)

 [![github pullrequest comment source](_images/kamelets/github-pullrequest-comment-source.svg) GitHub Pull Request Comments Source](github-pullrequest-comment-source.md)

 [![github pullrequest source](_images/kamelets/github-pullrequest-source.svg) GitHub Pull Request Source](github-pullrequest-source.md)

 [![github tag source](_images/kamelets/github-tag-source.svg) GitHub Tag Source](github-tag-source.md)

 [![google bigquery sink](_images/kamelets/google-bigquery-sink.svg) Google Big Query Sink](google-bigquery-sink.md)

 [![google calendar source](_images/kamelets/google-calendar-source.svg) Google Calendar Source](google-calendar-source.md)

 [![google mail source](_images/kamelets/google-mail-source.svg) Google Mail Source](google-mail-source.md)

 [![google pubsub sink](_images/kamelets/google-pubsub-sink.svg) Google Pubsub Sink](google-pubsub-sink.md)

 [![google pubsub source](_images/kamelets/google-pubsub-source.svg) Google Pubsub Source](google-pubsub-source.md)

 [![google sheets sink](_images/kamelets/google-sheets-sink.svg) Google Sheets Sink](google-sheets-sink.md)

 [![google sheets source](_images/kamelets/google-sheets-source.svg) Google Sheets Source](google-sheets-source.md)

 [![google storage event based source](_images/kamelets/google-storage-event-based-source.svg) Google Storage Event-based Source](google-storage-event-based-source.md)

 [![google storage sink](_images/kamelets/google-storage-sink.svg) Google Storage Sink](google-storage-sink.md)

 [![google storage source](_images/kamelets/google-storage-source.svg) Google Storage Source](google-storage-source.md)

 [![google vertexai sink](_images/kamelets/google-vertexai-sink.svg) Google Vertex AI Sink](google-vertexai-sink.md)

 [![graphql sink](_images/kamelets/graphql-sink.svg) GraphQL Sink](graphql-sink.md)

 [![has header filter action](_images/kamelets/has-header-filter-action.svg) Has Header Filter Action](has-header-filter-action.md)

 [![header matches filter action](_images/kamelets/header-matches-filter-action.svg) Header Matches Filter Action](header-matches-filter-action.md)

 [![hoist field action](_images/kamelets/hoist-field-action.svg) Hoist Field Action](hoist-field-action.md)

 [![http sink](_images/kamelets/http-sink.svg) HTTP Sink](http-sink.md)

 [![http source](_images/kamelets/http-source.svg) HTTP Source](http-source.md)

 [![ibm cos sink](_images/kamelets/ibm-cos-sink.svg) IBM Cloud Object Storage Sink](ibm-cos-sink.md)

 [![ibm cos source](_images/kamelets/ibm-cos-source.svg) IBM Cloud Object Storage Source](ibm-cos-source.md)

 [![infinispan sink](_images/kamelets/infinispan-sink.svg) Infinispan Sink](infinispan-sink.md)

 [![infinispan source](_images/kamelets/infinispan-source.svg) Infinispan Source](infinispan-source.md)

 [![insert field action](_images/kamelets/insert-field-action.svg) Insert Field Action](insert-field-action.md)

 [![insert header action](_images/kamelets/insert-header-action.svg) Insert Header Action](insert-header-action.md)

 [![is tombstone filter action](_images/kamelets/is-tombstone-filter-action.svg) Is Tombstone Filter Action](is-tombstone-filter-action.md)

 [![jira add comment sink](_images/kamelets/jira-add-comment-sink.svg) Jira Add Comment Sink](jira-add-comment-sink.md)

 [![jira add issue sink](_images/kamelets/jira-add-issue-sink.svg) Jira Add Issue Sink](jira-add-issue-sink.md)

 [![jira oauth source](_images/kamelets/jira-oauth-source.svg) Jira oauth Source](jira-oauth-source.md)

 [![jira source](_images/kamelets/jira-source.svg) Jira Source](jira-source.md)

 [![jira transition issue sink](_images/kamelets/jira-transition-issue-sink.svg) Jira Transition Issue Sink](jira-transition-issue-sink.md)

 [![jira update issue sink](_images/kamelets/jira-update-issue-sink.svg) Jira Update Issue Sink](jira-update-issue-sink.md)

 [![jms amqp 10 sink](_images/kamelets/jms-amqp-10-sink.svg) JMS - AMQP 1.0 Sink](jms-amqp-10-sink.md)

 [![jms amqp 10 source](_images/kamelets/jms-amqp-10-source.svg) JMS - AMQP 1.0 Source](jms-amqp-10-source.md)

 [![jms apache activemq sink](_images/kamelets/jms-apache-activemq-sink.svg) JMS - Apache ActiveMQ Classic Sink](jms-apache-activemq-sink.md)

 [![jms apache activemq source](_images/kamelets/jms-apache-activemq-source.svg) JMS - Apache ActiveMQ Classic Source](jms-apache-activemq-source.md)

 [![jms apache artemis sink](_images/kamelets/jms-apache-artemis-sink.svg) JMS - Apache Artemis Sink](jms-apache-artemis-sink.md)

 [![jms apache artemis source](_images/kamelets/jms-apache-artemis-source.svg) JMS - Apache Artemis Source](jms-apache-artemis-source.md)

 [![jms ibm mq sink](_images/kamelets/jms-ibm-mq-sink.svg) JMS - IBM MQ Sink](jms-ibm-mq-sink.md)

 [![jms ibm mq source](_images/kamelets/jms-ibm-mq-source.svg) JMS - IBM MQ Source](jms-ibm-mq-source.md)

 [![jolt transformation action](_images/kamelets/jolt-transformation-action.svg) Jolt Transformation Action](jolt-transformation-action.md)

 [![jslt action](_images/kamelets/jslt-action.svg) JSLT Action](jslt-action.md)

 [![json deserialize action](_images/kamelets/json-deserialize-action.svg) Json Deserialize Action](json-deserialize-action.md)

 [![json schema validator action](_images/kamelets/json-schema-validator-action.svg) Json Schema Validator Action](json-schema-validator-action.md)

 [![json serialize action](_images/kamelets/json-serialize-action.svg) Json Serialize Action](json-serialize-action.md)

 [![jsonata action](_images/kamelets/jsonata-action.svg) Jsonata Action](jsonata-action.md)

 [![kafka batch manual commit action](_images/kamelets/kafka-batch-manual-commit-action.svg) Kafka Batch Manual Commit Action](kafka-batch-manual-commit-action.md)

 [![kafka batch source](_images/kamelets/kafka-batch-source.svg) Kafka Batch Source](kafka-batch-source.md)

 [![kafka manual commit action](_images/kamelets/kafka-manual-commit-action.svg) Kafka Manual Commit Action](kafka-manual-commit-action.md)

 [![kafka share source](_images/kamelets/kafka-share-source.svg) Kafka Share Source](kafka-share-source.md)

 [![kafka sink](_images/kamelets/kafka-sink.svg) Kafka Sink](kafka-sink.md)

 [![kafka source](_images/kamelets/kafka-source.svg) Kafka Source](kafka-source.md)

 [![langchain4j ingest file source](_images/kamelets/langchain4j-ingest-file-source.svg) LangChain4j Ingest File Source](langchain4j-ingest-file-source.md)

 [![langchain4j ingest sink](_images/kamelets/langchain4j-ingest-sink.svg) LangChain4j Ingest Sink](langchain4j-ingest-sink.md)

 [![log action](_images/kamelets/log-action.svg) Log Action](log-action.md)

 [![log sink](_images/kamelets/log-sink.svg) Log Sink](log-sink.md)

 [![mail imap source](_images/kamelets/mail-imap-source.svg) Mail IMAP Source](mail-imap-source.md)

 [![mail sink](_images/kamelets/mail-sink.svg) Mail Sink](mail-sink.md)

 [![mariadb sink](_images/kamelets/mariadb-sink.svg) MariaDB Sink](mariadb-sink.md)

 [![mariadb source](_images/kamelets/mariadb-source.svg) MariaDB Source](mariadb-source.md)

 [![mask field action](_images/kamelets/mask-field-action.svg) Mask Fields Action](mask-field-action.md)

 [![message timestamp router action](_images/kamelets/message-timestamp-router-action.svg) Message Timestamp Router Action](message-timestamp-router-action.md)

 [![mllp sink](_images/kamelets/mllp-sink.svg) MLLP Sink](mllp-sink.md)

 [![mllp source](_images/kamelets/mllp-source.svg) MLLP Source](mllp-source.md)

 [![mongodb changes stream source](_images/kamelets/mongodb-changes-stream-source.svg) MongoDB Changes Stream Source](mongodb-changes-stream-source.md)

 [![mongodb sink](_images/kamelets/mongodb-sink.svg) MongoDB Sink](mongodb-sink.md)

 [![mongodb source](_images/kamelets/mongodb-source.svg) MongoDB Source](mongodb-source.md)

 [![mqtt5 sink](_images/kamelets/mqtt5-sink.svg) MQTT v5 Sink](mqtt5-sink.md)

 [![mqtt5 source](_images/kamelets/mqtt5-source.svg) MQTT 5 Source](mqtt5-source.md)

 [![ms exchange online imap oauth source](_images/kamelets/ms-exchange-online-imap-oauth-source.svg) Microsoft Exchange IMAP OAuth2 Source](ms-exchange-online-imap-oauth-source.md)

 [![mustache template action](_images/kamelets/mustache-template-action.svg) Mustache Template Action](mustache-template-action.md)

 [![mvel template action](_images/kamelets/mvel-template-action.svg) Mvel Template Action](mvel-template-action.md)

 [![mysql sink](_images/kamelets/mysql-sink.svg) MySQL Sink](mysql-sink.md)

 [![mysql source](_images/kamelets/mysql-source.svg) MySQL Source](mysql-source.md)

 [![nats sink](_images/kamelets/nats-sink.svg) NATS Sink](nats-sink.md)

 [![nats source](_images/kamelets/nats-source.svg) NATS Source](nats-source.md)

 [![nominatim geocode action](_images/kamelets/nominatim-geocode-action.svg) Nominatim GeoCode Action](nominatim-geocode-action.md)

 [![ogcapi features action](_images/kamelets/ogcapi-features-action.svg) OGC Api Feature Get Item Action](ogcapi-features-action.md)

 [![openai chat action](_images/kamelets/openai-chat-action.svg) OpenAI Chat Action](openai-chat-action.md)

 [![opensearch index sink](_images/kamelets/opensearch-index-sink.svg) OpenSearch Index Sink](opensearch-index-sink.md)

 [![opensearch search action](_images/kamelets/opensearch-search-action.svg) OpenSearch Search Action](opensearch-search-action.md)

 [![oracle database sink](_images/kamelets/oracle-database-sink.svg) Oracle Database Sink](oracle-database-sink.md)

 [![oracle database source](_images/kamelets/oracle-database-source.svg) Oracle Database Source](oracle-database-source.md)

 [![pdf action](_images/kamelets/pdf-action.svg) PDF Action](pdf-action.md)

 [![pgp decrypt action](_images/kamelets/pgp-decrypt-action.svg) PGP Decrypt Action](pgp-decrypt-action.md)

 [![pgp encrypt action](_images/kamelets/pgp-encrypt-action.svg) PGP Encrypt Action](pgp-encrypt-action.md)

 [![postgresql sink](_images/kamelets/postgresql-sink.svg) PostgreSQL Sink](postgresql-sink.md)

 [![postgresql source](_images/kamelets/postgresql-source.svg) PostgreSQL Source](postgresql-source.md)

 [![pqc kem action](_images/kamelets/pqc-kem-action.svg) PQC Key Encapsulation/Decapsulation Action](pqc-kem-action.md)

 [![pqc signature action](_images/kamelets/pqc-signature-action.svg) PQC Signature Action](pqc-signature-action.md)

 [![predicate filter action](_images/kamelets/predicate-filter-action.svg) Predicate Filter Action](predicate-filter-action.md)

 [![protobuf deserialize action](_images/kamelets/protobuf-deserialize-action.svg) Protobuf Deserialize Action](protobuf-deserialize-action.md)

 [![protobuf message action](_images/kamelets/protobuf-message-action.svg) Protobuf Message Action](protobuf-message-action.md)

 [![protobuf serialize action](_images/kamelets/protobuf-serialize-action.svg) Protobuf Serialize Action](protobuf-serialize-action.md)

 [![pulsar sink](_images/kamelets/pulsar-sink.svg) Pulsar Sink](pulsar-sink.md)

 [![pulsar source](_images/kamelets/pulsar-source.svg) Pulsar Source](pulsar-source.md)

 [![redis sink](_images/kamelets/redis-sink.svg) Redis Sink](redis-sink.md)

 [![redis source](_images/kamelets/redis-source.svg) Redis Source](redis-source.md)

 [![regex router action](_images/kamelets/regex-router-action.svg) Regex Router Action](regex-router-action.md)

 [![replace field action](_images/kamelets/replace-field-action.svg) Replace Field Action](replace-field-action.md)

 [![resolve pojo schema action](_images/kamelets/resolve-pojo-schema-action.svg) Resolve Schema Action](resolve-pojo-schema-action.md)

 [![rest openapi sink](_images/kamelets/rest-openapi-sink.svg) REST OpenAPI Sink](rest-openapi-sink.md)

 [![salesforce composite upsert sink](_images/kamelets/salesforce-composite-upsert-sink.svg) Salesforce composite upsert Sink](salesforce-composite-upsert-sink.md)

 [![salesforce create sink](_images/kamelets/salesforce-create-sink.svg) Salesforce Create Sink](salesforce-create-sink.md)

 [![salesforce delete sink](_images/kamelets/salesforce-delete-sink.svg) Salesforce Delete Sink](salesforce-delete-sink.md)

 [![salesforce pubsub source](_images/kamelets/salesforce-pubsub-source.svg) Salesforce Pub/Sub Source](salesforce-pubsub-source.md)

 [![salesforce source](_images/kamelets/salesforce-source.svg) Salesforce Source](salesforce-source.md)

 [![salesforce update sink](_images/kamelets/salesforce-update-sink.svg) Salesforce Update Sink](salesforce-update-sink.md)

 [![scp sink](_images/kamelets/scp-sink.svg) SCP Sink](scp-sink.md)

 [![set body action](_images/kamelets/set-body-action.svg) Set Body Action](set-body-action.md)

 [![set kafka key action](_images/kamelets/set-kafka-key-action.svg) Set Kafka Key Action](set-kafka-key-action.md)

 [![sftp sink](_images/kamelets/sftp-sink.svg) SFTP Sink](sftp-sink.md)

 [![sftp source](_images/kamelets/sftp-source.svg) SFTP Source](sftp-source.md)

 [![simple filter action](_images/kamelets/simple-filter-action.svg) Simple Filter Action](simple-filter-action.md)

 [![slack sink](_images/kamelets/slack-sink.svg) Slack Sink](slack-sink.md)

 [![slack source](_images/kamelets/slack-source.svg) Slack Source](slack-source.md)

 [![smb sink](_images/kamelets/smb-sink.svg) SMB Sink](smb-sink.md)

 [![smb source](_images/kamelets/smb-source.svg) SMB Source](smb-source.md)

 [![smpp sink](_images/kamelets/smpp-sink.svg) SMPP Sink](smpp-sink.md)

 [![smpp source](_images/kamelets/smpp-source.svg) SMPP Source](smpp-source.md)

 [![snmp source](_images/kamelets/snmp-source.svg) SNMP Source](snmp-source.md)

 [![snowflake sink](_images/kamelets/snowflake-sink.svg) Snowflake Sink](snowflake-sink.md)

 [![snowflake source](_images/kamelets/snowflake-source.svg) Snowflake Source](snowflake-source.md)

 [![soap action](_images/kamelets/soap-action.svg) SOAP Action](soap-action.md)

 [![soap source](_images/kamelets/soap-source.svg) SOAP Source](soap-source.md)

 [![solr sink](_images/kamelets/solr-sink.svg) Solr Sink](solr-sink.md)

 [![solr source](_images/kamelets/solr-source.svg) Solr Source](solr-source.md)

 [![splunk hec sink](_images/kamelets/splunk-hec-sink.svg) Splunk HEC Sink](splunk-hec-sink.md)

 [![spring rabbitmq sink](_images/kamelets/spring-rabbitmq-sink.svg) RabbitMQ Sink](spring-rabbitmq-sink.md)

 [![spring rabbitmq source](_images/kamelets/spring-rabbitmq-source.svg) RabbitMQ Source](spring-rabbitmq-source.md)

 [![sqlserver sink](_images/kamelets/sqlserver-sink.svg) Microsoft SQL Server Sink](sqlserver-sink.md)

 [![sqlserver source](_images/kamelets/sqlserver-source.svg) Microsoft SQL Server Source](sqlserver-source.md)

 [![ssh sink](_images/kamelets/ssh-sink.svg) SSH Sink](ssh-sink.md)

 [![ssh source](_images/kamelets/ssh-source.svg) SSH Source](ssh-source.md)

 [![string template action](_images/kamelets/string-template-action.svg) String Template Action](string-template-action.md)

 [![telegram sink](_images/kamelets/telegram-sink.svg) Telegram Sink](telegram-sink.md)

 [![telegram source](_images/kamelets/telegram-source.svg) Telegram Source](telegram-source.md)

 [![throttle action](_images/kamelets/throttle-action.svg) Throttle Action](throttle-action.md)

 [![tika extract text action](_images/kamelets/tika-extract-text-action.svg) Tika Extract Text Action](tika-extract-text-action.md)

 [![timer source](_images/kamelets/timer-source.svg) Timer Source](timer-source.md)

 [![timestamp router action](_images/kamelets/timestamp-router-action.svg) Timestamp Router Action](timestamp-router-action.md)

 [![topic name matches filter action](_images/kamelets/topic-name-matches-filter-action.svg) Kafka Topic Name Matches Filter Action](topic-name-matches-filter-action.md)

 [![value to key action](_images/kamelets/value-to-key-action.svg) Value to Key Action](value-to-key-action.md)

 [![velocity template action](_images/kamelets/velocity-template-action.svg) Velocity Template Action](velocity-template-action.md)

 [![webhook source](_images/kamelets/webhook-source.svg) Webhook Source](webhook-source.md)

 [![websocket sink](_images/kamelets/websocket-sink.svg) WebSocket Sink](websocket-sink.md)

 [![websocket source](_images/kamelets/websocket-source.svg) WebSocket Source](websocket-source.md)

 [![xj identity action](_images/kamelets/xj-identity-action.svg) XJ Identity Action](xj-identity-action.md)

 [![xj template action](_images/kamelets/xj-template-action.svg) XJ Template Action](xj-template-action.md)

 [![xml schema validator action](_images/kamelets/xml-schema-validator-action.svg) XML Schema Validator Action](xml-schema-validator-action.md)

 [![xpath filter action](_images/kamelets/xpath-filter-action.svg) XPath Filter Action](xpath-filter-action.md)

 [![xslt action](_images/kamelets/xslt-action.svg) XSLT Action](xslt-action.md)

[Kamelets Developer Guide](development.md)

[Security Model](security-model.md)

[Testing a Kamelet](testing.md)

[Using Kamelets](using.md)