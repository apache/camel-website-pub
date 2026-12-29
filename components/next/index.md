# Components Index

Index of all Camel components.

# Components

## Core Components

Below is the list of core components that are provided by Apache Camel.

Number of Core Components: 29 in 26 JAR artifacts (0 deprecated)

    
| Component | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [Bean](bean-component.md) | camel-bean | Stable | 1.0 | Invoke a method of a Java bean, looked up by name in the Camel registry or created from a class name. |
| [Browse](browse-component.md) | camel-browse | Stable | 1.3 | Keep the messages sent to the endpoint in memory, so that tests, tools and the developer console can browse them. |
| [Class](class-component.md) | camel-bean | Stable | 2.4 | Invoke a method of a Java bean given by its fully qualified class name. |
| [Control Bus](controlbus-component.md) | camel-controlbus | Stable | 2.11 | Manage and monitor Camel routes. |
| [Data Format](dataformat-component.md) | camel-dataformat | Stable | 2.12 | Marshal or unmarshal the message body with a Camel data format, such as JAXB, CSV or JSON. |
| [Dataset](dataset-component.md) | camel-dataset | Stable | 1.3 | Send the messages of a DataSet for load and soak testing, and check that the messages received match the DataSet. |
| [DataSet Test](dataset-test-component.md) | camel-dataset | Stable | 1.3 | Check that the messages received match the expected bodies, which are polled from another endpoint on startup. |
| [Direct](direct-component.md) | camel-direct | Stable | 1.0 | Call another route in the same CamelContext synchronously. |
| [Dynamic Router](dynamic-router-component.md) | camel-dynamic-router | Stable | 3.15 | Route exchanges to the subscribers of a channel whose predicates match, where the subscriptions can change at runtime. |
| [Event](event-component.md) | camel-event | Stable | 4.19 | Receive the internal events of the CamelContext, such as a route that started or an exchange that failed. |
| [Exec](exec-component.md) | camel-exec | Stable | 2.3 | Execute commands on the underlying operating system. |
| [File](file-component.md) | camel-file | Stable | 1.0 | Read and write files in a directory of the file system. |
| [Kamelet](kamelet-component.md) | camel-kamelet | Stable | 3.8 | Send messages to or consume messages from Kamelets, the route templates from which Camel creates a route for each use. |
| [Language](language-component.md) | camel-language | Stable | 2.5 | Execute scripts in any of the languages supported by Camel. |
| [Log Data](log-component.md) | camel-log | Stable | 1.1 | Log the exchanges that pass through a route, or their throughput, with an SLF4J logger. |
| [Mock](mock-component.md) | camel-mock | Stable | 1.0 | Test routes by recording the messages sent to the endpoint and checking them against expectations. |
| [Once](once-component.md) | camel-once | Stable | 4.17 | Send a single message to the route once, after the route starts, which is useful for development and testing. |
| [Ref](ref-component.md) | camel-ref | Stable | 1.2 | Send messages to, or receive messages from, an endpoint that is looked up by name in the Camel registry. |
| [REST](rest-component.md) | camel-rest | Stable | 2.14 | Expose REST services or call external REST services. |
| [REST API](rest-api-component.md) | camel-rest | Stable | 2.16 | Expose the OpenAPI document of the REST services that are defined with the Rest DSL. |
| [Scheduler](scheduler-component.md) | camel-scheduler | Stable | 2.15 | Generate messages on a schedule, by default at a fixed delay using a java.util.concurrent.ScheduledExecutorService. |
| [SEDA](seda-component.md) | camel-seda | Stable | 1.1 | Call another route in the same CamelContext asynchronously, through an in-memory queue. |
| [Stream](stream-component.md) | camel-stream | Stable | 1.3 | Read from System.in, a file or an HTTP URL, and write to System.out, System.err, a file or an output stream in a message header. |
| [Stub](stub-component.md) | camel-stub | Stable | 2.10 | Replace any endpoint with an in-memory queue while developing or testing, by adding stub: in front of its URI. |
| [Timer](timer-component.md) | camel-timer | Stable | 1.0 | Generate messages in specified intervals using java.util.Timer. |
| [Validator](validator-component.md) | camel-validator | Stable | 1.1 | Validate the XML message body, or a header, against an XML schema with the JAXP Validation API. |
| [Wasm](wasm-component.md) | camel-wasm | Experimental | 4.4 | Run Wasm programs (WASI Preview 1 command modules) with the message body as standard input. |
| [XSLT](xslt-component.md) | camel-xslt | Stable | 1.3 | Transform XML messages with an XSLT stylesheet. |
| [XSLT Saxon](xslt-saxon-component.md) | camel-xslt-saxon | Stable | 3.0 | Transform XML messages with an XSLT stylesheet using Saxon, which supports XSLT 3.0. |

## Components

Below is the list of non-core components that are provided by Apache Camel.

Number of Non-Core Components: 400 in 326 JAR artifacts (14 deprecated)

    
| Component | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [A2A](a2a-component.md) | camel-a2a | Preview | 4.21 | Expose a route as an agent and call remote agents with the Agent2Agent (A2A) protocol. |
| [ActiveMQ 5.x](activemq-component.md) | camel-activemq | Stable | 1.0 | Send messages to and receive messages from an Apache ActiveMQ Classic 5.x broker with the ActiveMQ Classic JMS client. |
| [ActiveMQ 6.x](activemq6-component.md) | camel-activemq6 | Stable | 4.7 | Send messages to and consume messages from Apache ActiveMQ Classic 6.x brokers, using the JMS component with the ActiveMQ Classic client. |
| [AI](ai-summary.md) |  |  |  |  |
| [AI Guardrail](ai-guardrail-component.md) | camel-ai-guardrail | Preview | 4.25 | A Camel route that checks the user text before it reaches an AI model, or the answer of the model. |
| [AI Prompt](ai-prompt-component.md) | camel-ai-prompt | Preview | 4.24 | Expose a Camel route as a prompt that MCP clients list and get through the Camel MCP server. |
| [AI Resource](ai-resource-component.md) | camel-ai-resource | Preview | 4.23 | Expose a Camel route as a read-only resource that MCP clients list and read through the Camel MCP server. |
| [AI Tool](ai-tool-component.md) | camel-ai-tool | Preview | 4.22 | Expose a Camel route as a tool that a model calls through a Camel AI producer, or that MCP clients call through the Camel MCP server. |
| [Alibaba Cloud](alibaba-summary.md) |  |  |  |  |
| [Alibaba EventBridge](alibaba-eventbridge-component.md) | camel-alibaba-eventbridge | Preview | 4.23 | Publish events to Alibaba Cloud EventBridge. |
| [Alibaba Function Compute (FC)](alibaba-fc-component.md) | camel-alibaba-fc | Preview | 4.23 | Invoke serverless functions on Alibaba Cloud Function Compute (FC). |
| [Alibaba Key Management Service (KMS)](alibaba-kms-component.md) | camel-alibaba-kms | Preview | 4.23 | Encrypt and decrypt data using Alibaba Cloud Key Management Service (KMS). |
| [Alibaba Object Storage Service (OSS)](alibaba-oss-component.md) | camel-alibaba-oss | Preview | 4.23 | Store and retrieve objects in Alibaba Cloud Object Storage Service (OSS). |
| [Alibaba Short Message Service (SMS)](alibaba-sms-component.md) | camel-alibaba-sms | Preview | 4.23 | Send SMS messages using Alibaba Cloud Short Message Service (SMS). |
| [Alibaba Simple Log Service (SLS)](alibaba-sls-component.md) | camel-alibaba-sls | Preview | 4.23 | Write logs, query logs, and list Logstores on Alibaba Cloud Simple Log Service (SLS). |
| [Alibaba Simple Message Queue (SMQ)](alibaba-mns-component.md) | camel-alibaba-mns | Preview | 4.23 | Send and receive messages using Alibaba Cloud Simple Message Queue (SMQ, formerly MNS). |
| [Alibaba Tablestore (OTS)](alibaba-ots-component.md) | camel-alibaba-ots | Preview | 4.23 | Perform row operations on Alibaba Cloud Tablestore (OTS). |
| [AMQP](amqp-component.md) | camel-amqp | Stable | 1.2 | Send and receive messages over AMQP 1.0 with the Apache Qpid JMS client. |
| [Apicurio Registry](apicurio-registry-component.md) | camel-apicurio-registry | Preview | 4.24 | Manage groups, artifacts and artifact versions in Apicurio Registry 3.x, and poll for new versions of an artifact. |
| [ArangoDb](arangodb-component.md) | camel-arangodb | Stable | 3.5 | Store, find, update and delete documents, vertices and edges in an ArangoDB database, and run AQL queries. |
| [AS2](as2-component.md) | camel-as2 | Stable | 2.22 | Send and receive EDI messages over HTTP with the AS2 protocol (RFC 4130). |
| [Asterisk](asterisk-component.md) | camel-asterisk | Stable | 2.18 | Receive events from an Asterisk PBX server and send actions to it over the Asterisk Manager Interface (AMI). |
| [Atmosphere Websocket](atmosphere-websocket-component.md) | camel-atmosphere-websocket | Stable | 2.14 | Receive messages from WebSocket clients that connect to a CamelWebSocketServlet with the Atmosphere framework, and send messages to them. |
| [Atom](atom-component.md) | camel-atom | Stable | 1.2 | Poll an Atom feed and receive its entries. |
| [Avro RPC](avro-component.md) | camel-avro-rpc | Stable | 2.10 | Call and expose Apache Avro RPC services over HTTP or Netty. |
| [AWS](aws-summary.md) |  |  |  |  |
| [AWS Athena](aws2-athena-component.md) | camel-aws2-athena | Stable | 3.4 | Run SQL queries with AWS Athena and read the state and the results of query executions. |
| [AWS Bedrock](aws-bedrock-component.md) | camel-aws-bedrock | Stable | 4.5 | Invoke Amazon Bedrock foundation models with the InvokeModel and Converse APIs, and check content with Bedrock guardrails. |
| [AWS Bedrock Agent](aws-bedrock-agent-component.md) | camel-aws-bedrock | Stable | 4.5 | Start and list the ingestion jobs that sync a data source into an Amazon Bedrock knowledge base, and poll the status of one. |
| [AWS Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md) | camel-aws-bedrock | Stable | 4.5 | Query Amazon Bedrock knowledge bases, and invoke Amazon Bedrock agents, inline agents and flows. |
| [AWS CloudTrail](aws-cloudtrail-component.md) | camel-aws-cloudtrail | Stable | 3.19 | Receive the management events of an AWS account from Amazon CloudTrail. |
| [AWS CloudWatch](aws2-cw-component.md) | camel-aws2-cw | Stable | 3.1 | Send metric data to Amazon CloudWatch, list metrics and describe alarms. |
| [AWS Comprehend](aws2-comprehend-component.md) | camel-aws2-comprehend | Stable | 4.18 | Analyze text with Amazon Comprehend: detect its dominant language, entities, key phrases, sentiment, syntax, personal data (PII) and toxic content, or classify it with a document classifier endpoint. |
| [AWS Config Service](aws-config-component.md) | camel-aws-config | Stable | 4.3 | Create, update and delete AWS Config rules and conformance packs, and describe the compliance of the rules. |
| [AWS DynamoDB](aws2-ddb-component.md) | camel-aws2-ddb | Stable | 3.1 | Store and retrieve data from AWS DynamoDB. |
| [AWS DynamoDB Streams](aws2-ddbstream-component.md) | camel-aws2-ddb | Stable | 3.1 | Receive the change records of a table from AWS DynamoDB Streams. |
| [AWS Elastic Compute Cloud (EC2)](aws2-ec2-component.md) | camel-aws2-ec2 | Stable | 3.1 | Launch, start, stop, reboot, terminate, describe, monitor and tag instances in AWS Elastic Compute Cloud (EC2). |
| [AWS Elastic Container Service (ECS)](aws2-ecs-component.md) | camel-aws2-ecs | Stable | 3.1 | Create, describe, list and delete clusters of AWS Elastic Container Service (ECS). |
| [AWS Elastic Kubernetes Service (EKS)](aws2-eks-component.md) | camel-aws2-eks | Stable | 3.1 | Create, describe, list and delete clusters of Amazon Elastic Kubernetes Service (EKS). |
| [AWS Eventbridge](aws2-eventbridge-component.md) | camel-aws2-eventbridge | Stable | 3.6 | Send events to AWS EventBridge, manage the rules and targets of an event bus, and receive the events of a rule through an Amazon SQS queue. |
| [AWS Identity and Access Management (IAM)](aws2-iam-component.md) | camel-aws2-iam | Stable | 3.1 | Manage users, groups, roles, managed policies, access keys and instance profiles in AWS Identity and Access Management (IAM). |
| [AWS Key Management Service (KMS)](aws2-kms-component.md) | camel-aws2-kms | Stable | 3.1 | Create, describe, list, enable, disable and schedule the deletion of keys, and encrypt, decrypt and generate data keys, in AWS Key Management Service (KMS). |
| [AWS Kinesis](aws2-kinesis-component.md) | camel-aws2-kinesis | Stable | 3.2 | Send records to and receive records from Amazon Kinesis Data Streams. |
| [AWS Kinesis Firehose](aws2-kinesis-firehose-component.md) | camel-aws2-kinesis | Stable | 3.2 | Send records to Amazon Data Firehose and manage its delivery streams. |
| [AWS Lambda](aws2-lambda-component.md) | camel-aws2-lambda | Stable | 3.2 | Manage and invoke AWS Lambda functions. |
| [AWS Managed Streaming for Apache Kafka (MSK)](aws2-msk-component.md) | camel-aws2-msk | Stable | 3.1 | Create, describe, delete and list clusters in Amazon Managed Streaming for Apache Kafka (MSK). |
| [AWS MQ](aws2-mq-component.md) | camel-aws2-mq | Stable | 3.1 | Create, describe, update, reboot, delete and list brokers in Amazon MQ. |
| [AWS Parameter Store](aws-parameter-store-component.md) | camel-aws-parameter-store | Stable | 4.17 | Manage parameters using AWS Systems Manager (SSM) Parameter Store. |
| [AWS Polly](aws2-polly-component.md) | camel-aws2-polly | Stable | 4.18 | Synthesize speech from text or SSML with Amazon Polly, and manage its pronunciation lexicons and speech synthesis tasks. |
| [AWS RedshiftData](aws2-redshift-data-component.md) | camel-aws2-redshift | Stable | 4.1 | Run SQL statements and read database metadata in Amazon Redshift through the Amazon Redshift Data API. |
| [AWS Rekognition](aws2-rekognition-component.md) | camel-aws2-rekognition | Stable | 4.17 | Analyze images with Amazon Rekognition: detect faces, labels, moderation labels, text, celebrities and protective equipment, compare and search faces, and manage face collections, users and media analysis jobs. |
| [AWS S3 Storage Service](aws2-s3-component.md) | camel-aws2-s3 | Stable | 3.2 | Store and retrieve objects from AWS S3 Storage Service. |
| [AWS S3 Vectors](aws2-s3-vectors-component.md) | camel-aws2-s3-vectors | Stable | 4.17 | Store and query vector embeddings using AWS S3 Vectors with similarity search. |
| [AWS Secrets Manager](aws-secrets-manager-component.md) | camel-aws-secrets-manager | Stable | 3.9 | Create, get, list, update, rotate, replicate, delete and restore secrets in AWS Secrets Manager. |
| [AWS Security Hub](aws-security-hub-component.md) | camel-aws-security-hub | Stable | 4.18 | Import, query and update security findings in AWS Security Hub. |
| [AWS Security Token Service (STS)](aws2-sts-component.md) | camel-aws2-sts | Stable | 3.5 | Get temporary AWS credentials from AWS Security Token Service (STS) by assuming an IAM role or with a session or federation token. |
| [AWS Simple Email Service (SES)](aws2-ses-component.md) | camel-aws2-ses | Stable | 3.1 | Send emails through Amazon Simple Email Service (SES). |
| [AWS Simple Notification System (SNS)](aws2-sns-component.md) | camel-aws2-sns | Stable | 3.1 | Publish messages to a topic of Amazon Simple Notification Service (SNS). |
| [AWS Simple Queue Service (SQS)](aws2-sqs-component.md) | camel-aws2-sqs | Stable | 3.1 | Send messages to and receive messages from a queue of Amazon Simple Queue Service (SQS). |
| [AWS StepFunctions](aws2-step-functions-component.md) | camel-aws2-step-functions | Stable | 4.0 | Manage the state machines and activities of AWS Step Functions, and start, stop and inspect their executions. |
| [AWS Textract](aws2-textract-component.md) | camel-aws2-textract | Stable | 4.15 | Detect the text of documents and analyze their forms, tables, invoices and receipts with Amazon Textract. |
| [AWS Timestream](aws2-timestream-component.md) | camel-aws2-timestream | Stable | 4.1 | Write records to and query the time-series data of Amazon Timestream for LiveAnalytics, and manage its databases, tables, batch load tasks and scheduled queries. |
| [AWS Transcribe](aws2-transcribe-component.md) | camel-aws2-transcribe | Stable | 4.15 | Transcribe speech in audio and video files in S3 to text with Amazon Transcribe, and manage its custom vocabularies, vocabulary filters and language models. |
| [AWS Translate](aws2-translate-component.md) | camel-aws2-translate | Stable | 3.1 | Translate text from a source language into a target language with Amazon Translate. |
| [Azure](azure-summary.md) |  |  |  |  |
| [Azure CosmosDB](azure-cosmosdb-component.md) | camel-azure-cosmosdb | Stable | 3.10 | Store, read and query items in Azure Cosmos DB, and receive the changes of a container from its change feed. |
| [Azure Event Grid](azure-eventgrid-component.md) | camel-azure-eventgrid | Stable | 4.17 | Send events to Azure Event Grid topics. |
| [Azure Event Hubs](azure-eventhubs-component.md) | camel-azure-eventhubs | Stable | 3.5 | Send events to and receive events from Azure Event Hubs over AMQP. |
| [Azure Files](azure-files-component.md) | camel-azure-files | Preview | 3.22 | Read files from and write files to a file share in Azure Files. |
| [Azure Functions](azure-functions-component.md) | camel-azure-functions | Stable | 4.19 | Invoke and manage Azure Functions. |
| [Azure IoT Hub](azure-iothub-component.md) | camel-azure-iothub | Preview | 4.24 | Send device-to-cloud telemetry messages and device twin reported properties to Azure IoT Hub. |
| [Azure Key Vault](azure-key-vault-component.md) | camel-azure-key-vault | Stable | 3.17 | Create, get, update, delete and purge secrets in Azure Key Vault. |
| [Azure ServiceBus](azure-servicebus-component.md) | camel-azure-servicebus | Stable | 3.12 | Send and receive messages to/from Azure Service Bus. |
| [Azure Storage Blob Service](azure-storage-blob-component.md) | camel-azure-storage-blob | Stable | 3.3 | Store, retrieve and manage blobs in Azure Blob Storage. |
| [Azure Storage Data Lake Service](azure-storage-datalake-component.md) | camel-azure-storage-datalake | Stable | 3.8 | Sends and receives files to/from Azure Data Lake Storage. |
| [Azure Storage Queue Service](azure-storage-queue-component.md) | camel-azure-storage-queue | Stable | 3.3 | Send messages to and receive messages from the queues of Azure Queue Storage. |
| [Bean Validator](bean-validator-component.md) | camel-bean-validator | Stable | 2.3 | Validate the message body against its Jakarta Bean Validation constraints, failing with a BeanValidationException on a violation. |
| [Bonita](bonita-component.md) | camel-bonita | Stable | 2.19 | Start cases of processes in a remote Bonita engine through its REST API. |
| [Box](box-component.md) | camel-box | Stable | 2.14 | Upload, download and manage the files, folders, comments, collaborations, tasks, groups and users of Box, and receive the events of a Box user. |
| [Braintree](braintree-component.md) | camel-braintree | Stable | 2.17 | Process payments and manage customers, payment methods, subscriptions and disputes with the Braintree payment gateway. |
| [Caffeine Cache](caffeine-cache-component.md) | camel-caffeine | Stable | 2.20 | Store, get and invalidate entries in a local Caffeine cache. |
| [Caffeine LoadCache](caffeine-loadcache-component.md) | camel-caffeine | Stable | 2.20 | Store, get and invalidate entries in a local Caffeine LoadingCache, which loads missing entries with a CacheLoader. |
| [Camunda](camunda-component.md) | camel-camunda | Preview | 4.19 | Start process instances, publish messages, deploy resources and work on jobs of a Camunda 8 cluster. |
| [Cassandra CQL](cql-component.md) | camel-cassandraql | Stable | 2.15 | Query and update an Apache Cassandra database with CQL statements. |
| [Cedar](cedar-component.md) | camel-cedar | Preview | 4.24 | Evaluate embedded Cedar policies to decide whether a principal may perform an action on a resource, and record the allow, deny or error outcome on the exchange. |
| [ChatScript](chatscript-component.md) | camel-chatscript | Stable | 3.0 | Send a message to a bot on a ChatScript server and receive the reply of the bot. |
| [Chunk](chunk-component.md) | camel-chunk | Stable | 2.15 | Transform a message into text with a Chunk template. |
| [Citrus](citrus-component.md) | camel-test-citrus | Preview | 4.24 | Validate the exchanges a route sends against expected messages with Citrus message validation, and reply with simulated responses, in route tests. |
| [ClickHouse](clickhouse-component.md) | camel-clickhouse | Stable | 4.22 | Insert data into tables of the ClickHouse columnar database and run SQL queries. |
| [ClickUp](clickup-component.md) | camel-clickup | Preview | 4.9 | Receive events from a ClickUp Workspace through a webhook. |
| [CM SMS Gateway](cm-sms-component.md) | camel-cm-sms | Stable | 2.18 | Send SMS messages via the CM.com SMS Gateway. |
| [CoAP](coap-component.md) | camel-coap | Stable | 2.16 | Send and receive messages to/from CoAP (Constrained Application Protocol) capable devices. |
| [CometD](cometd-component.md) | camel-cometd | Stable | 2.0 | Publish messages to web clients and receive their messages with the CometD/Bayeux protocol, through an embedded Jetty server. |
| [Consul](consul-component.md) | camel-consul | Stable | 2.18 | Read, write and watch keys and events in Consul, and query or register its services, nodes, health checks and sessions. |
| [Couchbase](couchbase-component.md) | camel-couchbase | Stable | 2.19 | Poll documents from a Couchbase bucket with SQL++ (N1QL) or view queries, and store, get or remove documents by id. |
| [CouchDB](couchdb-component.md) | camel-couchdb | Stable | 2.11 | Receive the changes of a CouchDB database from its \_changes feed, and save, get and delete documents in a CouchDB database. |
| [Cron](cron-component.md) | camel-cron | Stable | 3.1 | Trigger events at the times of a cron expression, using a cron implementation such as camel-quartz or camel-spring. |
| [Crypto (JCE)](crypto-component.md) | camel-crypto | Stable | 2.3 | Sign message bodies and verify their signatures with java.security.Signature of the Java Cryptography Architecture. |
| [CXF](cxf-component.md) | camel-cxf-soap | Stable | 1.0 | Expose SOAP services, or invoke operations of SOAP services, using Apache CXF. |
| [CXF-RS](cxfrs-component.md) | camel-cxf-rest | Stable | 2.0 | Expose REST services described by JAX-RS resource classes, or send requests to REST services, using Apache CXF. |
| [CyberArk Vault](cyberark-vault-component.md) | camel-cyberark-vault | Stable | 4.17 | Retrieve and store secrets in CyberArk Conjur. |
| [Dapr](dapr-component.md) | camel-dapr | Stable | 4.12 | Invoke services, manage state, publish and subscribe to events, and use the bindings, secrets, configuration, locks and workflows of the Dapr building blocks through the Dapr sidecar. |
| [Debezium](debezium-summary.md) |  |  |  |  |
| [Debezium DB2 Connector](debezium-db2-component.md) | camel-debezium-db2 | Stable | 3.17 | Capture the row changes of tables in an IBM Db2 database with the Debezium Db2 connector. |
| [Debezium MongoDB Connector](debezium-mongodb-component.md) | camel-debezium-mongodb | Stable | 3.0 | Capture the document changes of collections in a MongoDB replica set or sharded cluster with the Debezium MongoDB connector. |
| [Debezium MySQL Connector](debezium-mysql-component.md) | camel-debezium-mysql | Stable | 3.0 | Capture the row changes of tables in a MySQL database with the Debezium MySQL connector. |
| [Debezium Oracle Connector](debezium-oracle-component.md) | camel-debezium-oracle | Stable | 3.17 | Capture the row changes of tables in an Oracle database with the Debezium Oracle connector. |
| [Debezium PostgreSQL Connector](debezium-postgres-component.md) | camel-debezium-postgres | Stable | 3.0 | Capture the row changes of tables in a PostgreSQL database with the Debezium PostgreSQL connector. |
| [Debezium SQL Server Connector](debezium-sqlserver-component.md) | camel-debezium-sqlserver | Stable | 3.0 | Capture the row changes of tables in a SQL Server database with the Debezium SQL Server connector. |
| [Deep Java Library](djl-component.md) | camel-djl | Stable | 3.3 | Run inference with a deep learning model on the message body using Deep Java Library (DJL). |
| [DFDL](dfdl-component.md) | camel-dfdl | Stable | 4.11 | Transform fixed format data, such as EDI messages, to and from XML with a DFDL (Data Format Description Language) schema, using Apache Daffodil. |
| [DHIS2](dhis2-component.md) | camel-dhis2 | Stable | 4.0 | Get, create, update and delete DHIS2 resources and generate the DHIS2 analytics tables through the DHIS2 Web API. |
| [Disruptor](disruptor-component.md) | camel-disruptor | Stable | 2.12 | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). |
| [Disruptor VM](disruptor-vm-component.md) | camel-disruptor | Stable | 2.12 | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). |
| [DNS](dns-component.md) | camel-dns | Stable | 2.7 | Query DNS records and resolve host names to IP addresses, using the dnsjava library. |
| [Docker](docker-component.md) | camel-docker | Stable | 2.15 | Manage Docker containers, images and networks, and receive Docker events and container statistics. |
| [Docling](docling-component.md) | camel-docling | Stable | 4.15 | Convert documents such as PDF, Word or HTML files to Markdown, HTML, JSON or text, extract their metadata or chunk them, with the docling CLI or a docling-serve server. |
| [Drill](drill-component.md) | camel-drill | Stable | 2.19 | Perform queries against an Apache Drill cluster. |
| [Dropbox](dropbox-component.md) | camel-dropbox | Stable | 2.14 | Upload, download, move, delete and search files and folders on Dropbox. |
| [DuckDB](duckdb-component.md) | camel-duckdb | Stable | 4.22 | Execute SQL statements and queries, insert rows and bulk load files into DuckDB, the in-process analytical SQL database. |
| [Dynamic Router Control](dynamic-router-control-component.md) | camel-dynamic-router | Stable | 4.4 | Add, update and remove the subscriptions of the channels of the Dynamic Router, and list them with their routing statistics. |
| [Ehcache](ehcache-component.md) | camel-ehcache | Stable | 2.18 | Store, get and remove the entries of an Ehcache 3 cache, and receive the events of its entries. |
| [Elasticsearch](elasticsearch-component.md) | camel-elasticsearch | Stable | 3.19 | Index, update, get, search and delete documents and indices in Elasticsearch with the Java API Client. |
| [Elasticsearch Low level Rest Client](elasticsearch-rest-client-component.md) | camel-elasticsearch-rest-client | Stable | 4.3 | Index, get, delete and search documents, and create and delete indices, in Elasticsearch or OpenSearch with the Elasticsearch low-level REST client. |
| [FHIR](fhir-component.md) | camel-fhir | Stable | 2.23 | Create, read, update, delete and search healthcare resources on a FHIR (Fast Healthcare Interoperability Resources) server with the HAPI FHIR client. |
| [File Watch](file-watch-component.md) | camel-file-watch | Stable | 3.0 | Receive an event when a file or directory is created, modified or deleted in a directory of the file system. |
| [Flatpack](flatpack-component.md) | camel-flatpack | Stable | 1.4 | Parse fixed-length and delimited files with the FlatPack library, and send the rows to the consumers of the same endpoint. |
| [Flink](flink-component.md) | camel-flink | Stable | 2.18 | Run Apache Flink DataStream jobs, passing the message body to a callback that builds the job. |
| [Flowable](flowable-component.md) | camel-flowable | Stable | 4.9 | Send events to and receive events from Flowable BPMN processes and CMMN cases through the channels of the Flowable Event Registry. |
| [FOP](fop-component.md) | camel-fop | Stable | 2.10 | Render XSL-FO documents into PDF, PostScript, PNG and other output formats with Apache FOP. |
| [Freemarker](freemarker-component.md) | camel-freemarker | Stable | 2.10 | Render a FreeMarker template with the data of the message and use the text it writes as the new message body. |
| [FTP](ftp-component.md) | camel-ftp | Stable | 1.1 | Upload files to and download files from FTP servers. |
| [FTPS](ftps-component.md) | camel-ftp | Stable | 2.2 | Upload files to and download files from FTP servers over TLS (FTPS). |
| [Geocoder](geocoder-component.md) | camel-geocoder | Stable | 2.12 | Look up the latitude and longitude of an address, or the address of a latitude and longitude, with Google or a Nominatim server. |
| [Git](git-component.md) | camel-git | Stable | 2.16 | Run git operations, such as clone, commit, push and pull, on a local repository with JGit, and receive its commits, branches and tags. |
| [GitHub2](github2-component.md) | camel-github2 | Stable | 4.18 | Poll a GitHub repository for new commits, pull requests, comments, tags and events, and comment on and close pull requests, set commit statuses, read files and create issues. |
| [Google](google-summary.md) |  |  |  |  |
| [Google BigQuery](google-bigquery-component.md) | camel-google-bigquery | Stable | 2.20 | Insert rows into Google BigQuery tables. |
| [Google BigQuery Standard SQL](google-bigquery-sql-component.md) | camel-google-bigquery | Stable | 2.23 | Run SQL queries and statements in Google BigQuery. |
| [Google Calendar](google-calendar-component.md) | camel-google-calendar | Stable | 2.15 | Manage calendars, events and access control rules in Google Calendar through the Google Calendar API. |
| [Google Calendar Stream](google-calendar-stream-component.md) | camel-google-calendar | Stable | 2.23 | Receive the events of a Google Calendar by polling the Google Calendar API. |
| [Google Cloud Functions](google-functions-component.md) | camel-google-functions | Stable | 3.9 | Manage and call functions in Google Cloud Functions. |
| [Google Cloud Speech To Text](google-speech-to-text-component.md) | camel-google-speech-to-text | Stable | 4.19 | Transcribe audio to text with the Google Cloud Speech-to-Text API. |
| [Google Cloud Text To Speech](google-text-to-speech-component.md) | camel-google-text-to-speech | Stable | 4.19 | Synthesize speech audio from text and list the available voices with Google Cloud Text-to-Speech. |
| [Google Cloud Vision](google-vision-component.md) | camel-google-vision | Stable | 4.19 | Detect labels, text, faces, logos, objects and more in images with the Google Cloud Vision API. |
| [Google Drive](google-drive-component.md) | camel-google-drive | Stable | 2.14 | Manage files in Google Drive. |
| [Google Firestore](google-firestore-component.md) | camel-google-firestore | Stable | 4.19 | Store, retrieve and query documents in Google Cloud Firestore collections. |
| [Google Mail](google-mail-component.md) | camel-google-mail | Stable | 2.15 | Send, read and manage the messages, drafts, threads and labels of a Google Mail (Gmail) mailbox with the Gmail API. |
| [Google Mail Stream](google-mail-stream-component.md) | camel-google-mail | Stable | 2.22 | Receive the mails of a Google Mail (Gmail) mailbox that match a search query, by polling the Gmail API. |
| [Google Pubsub](google-pubsub-component.md) | camel-google-pubsub | Stable | 2.19 | Send messages to Google Cloud Pub/Sub topics and receive messages from Pub/Sub subscriptions. |
| [Google Secret Manager](google-secret-manager-component.md) | camel-google-secret-manager | Stable | 3.16 | Create, access, list and delete secrets in Google Cloud Secret Manager. |
| [Google Sheets](google-sheets-component.md) | camel-google-sheets | Stable | 2.23 | Manage spreadsheets in Google Sheets. |
| [Google Sheets Stream](google-sheets-stream-component.md) | camel-google-sheets | Stable | 2.23 | Receive the values of ranges of a Google Sheets spreadsheet, or the whole spreadsheet, on every poll. |
| [Google Storage](google-storage-component.md) | camel-google-storage | Stable | 3.9 | Store and retrieve objects from Google Cloud Storage Service using the google-cloud-storage library. |
| [Google Vertex AI](google-vertexai-component.md) | camel-google-vertexai | Stable | 4.17 | Generate text, images and embeddings with Gemini, Imagen and partner models, such as Claude, on Google Cloud Vertex AI. |
| [GraphQL](graphql-component.md) | camel-graphql | Stable | 3.0 | Send GraphQL queries and mutations to external systems. |
| [gRPC](grpc-component.md) | camel-grpc | Stable | 2.19 | Expose gRPC services and call remote gRPC services, with Protocol Buffers messages over HTTP/2. |
| [HashiCorp Vault](hashicorp-vault-component.md) | camel-hashicorp-vault | Stable | 3.18 | Create, read, delete and list secrets in a KV version 2 secrets engine of HashiCorp Vault. |
| [Hazelcast](hazelcast-summary.md) | camel-hazelcast |  | 2.7 |  |
| [Hazelcast Instance](hazelcast-instance-component.md) | camel-hazelcast | Stable | 2.7 | Receive an event when a member joins or leaves a Hazelcast cluster. |
| [Hazelcast List](hazelcast-list-component.md) | camel-hazelcast | Stable | 2.7 | Add, get and remove the items of a Hazelcast distributed list, and receive an event when an item is added or removed. |
| [Hazelcast Map](hazelcast-map-component.md) | camel-hazelcast | Stable | 2.7 | Put, get, query and remove the entries of a Hazelcast distributed map, and receive an event when an entry changes. |
| [Hazelcast Multimap](hazelcast-multimap-component.md) | camel-hazelcast | Stable | 2.7 | Put, get and remove the values of the keys of a Hazelcast distributed multimap, and receive an event when an entry changes. |
| [Hazelcast PN Counter](hazelcast-pncounter-component.md) | camel-hazelcast | Stable | 4.19 | Increment, decrement and read a Hazelcast PN counter, a CRDT counter. |
| [Hazelcast Queue](hazelcast-queue-component.md) | camel-hazelcast | Stable | 2.7 | Add, poll and remove the items of a Hazelcast distributed queue, and receive its items or an event when an item is added or removed. |
| [Hazelcast Replicated Map](hazelcast-replicatedmap-component.md) | camel-hazelcast | Stable | 2.16 | Put, get and remove the entries of a Hazelcast replicated map, and receive an event when an entry changes. |
| [Hazelcast Ringbuffer](hazelcast-ringbuffer-component.md) | camel-hazelcast | Stable | 2.16 | Add items to a Hazelcast ringbuffer, and read the item at its head or its tail. |
| [Hazelcast SEDA](hazelcast-seda-component.md) | camel-hazelcast | Stable | 2.7 | Send and receive messages asynchronously between Camel routes, in the same or in different JVMs, through a Hazelcast queue. |
| [Hazelcast Set](hazelcast-set-component.md) | camel-hazelcast | Stable | 2.7 | Add and remove the items of a Hazelcast distributed set, and receive an event when an item is added or removed. |
| [Hazelcast Topic](hazelcast-topic-component.md) | camel-hazelcast | Stable | 2.15 | Publish messages to a Hazelcast topic, and receive the messages published to it. |
| [Hibernate](hibernate-component.md) | camel-hibernate | Preview | 4.24 | Run HQL queries, look up, insert and upsert entities, and poll entities from a relational database with Hibernate ORM. |
| [HiveMQ](hivemq-component.md) | camel-hivemq | Preview | 4.23 | Send messages to and receive messages from an MQTT broker with the HiveMQ MQTT Client. |
| [HTTP](http-component.md) | camel-http | Stable | 2.3 | Send requests to external HTTP servers using Apache HTTP Client 5.x. |
| [Huawei Cloud](hwcloud-summary.md) |  |  |  |  |
| [Huawei Cloud Face Recognition Service (FRS)](hwcloud-frs-component.md) | camel-huaweicloud-frs | Stable | 3.15 | Detect faces in images, compare the faces in two images and check the liveness of a person in a video with Huawei Cloud Face Recognition Service (FRS). |
| [Huawei Cloud Image Recognition](hwcloud-imagerecognition-component.md) | camel-huaweicloud-imagerecognition | Stable | 3.12 | Recognize celebrities and tag the objects, scenes and concepts in images with Huawei Cloud Image Recognition. |
| [Huawei Distributed Message Service (DMS)](hwcloud-dms-component.md) | camel-huaweicloud-dms | Stable | 3.12 | Create, update, query, list and delete Kafka and RabbitMQ instances of Huawei Cloud Distributed Message Service (DMS). |
| [Huawei FunctionGraph](hwcloud-functiongraph-component.md) | camel-huaweicloud-functiongraph | Stable | 3.11 | Invoke serverless functions in Huawei Cloud FunctionGraph. |
| [Huawei Identity and Access Management (IAM)](hwcloud-iam-component.md) | camel-huaweicloud-iam | Stable | 3.11 | List, read and update the users and user groups of Huawei Cloud Identity and Access Management (IAM). |
| [Huawei Object Storage Service (OBS)](hwcloud-obs-component.md) | camel-huaweicloud-obs | Stable | 3.12 | Upload, download and list objects and manage buckets of Huawei Cloud Object Storage Service (OBS). |
| [Huawei Simple Message Notification (SMN)](hwcloud-smn-component.md) | camel-huaweicloud-smn | Stable | 3.8 | Publish messages to topics of Huawei Cloud Simple Message Notification (SMN). |
| [Hugging Face](huggingface-component.md) | camel-huggingface | Stable | 4.19 | Run Hugging Face models for tasks such as text classification, summarization, chat and speech recognition, in a Python process of Deep Java Library (DJL). |
| [IBM](ibm-summary.md) |  |  |  |  |
| [IBM Cloud Object Storage](ibm-cos-component.md) | camel-ibm-cos | Stable | 4.16 | Store and retrieve objects from IBM Cloud Object Storage. |
| [IBM Secrets Manager](ibm-secrets-manager-component.md) | camel-ibm-secrets-manager | Stable | 4.11 | Create, get, update, list and delete secrets in IBM Cloud Secrets Manager. |
| [IBM Watson Discovery](ibm-watson-discovery-component.md) | camel-ibm-watson-discovery | Stable | 4.16 | Search an IBM Watson Discovery project with natural language queries and manage its collections and documents. |
| [IBM Watson Language](ibm-watson-language-component.md) | camel-ibm-watson-language | Stable-deprecated | 4.16 | Analyze text and web pages with IBM Watson Natural Language Understanding. |
| [IBM Watson Speech to Text](ibm-watson-speech-to-text-component.md) | camel-ibm-watson-speech-to-text | Stable | 4.17 | Transcribe audio to text with IBM Watson Speech to Text, and list or get its speech models and custom language models. |
| [IBM Watson Text to Speech](ibm-watson-text-to-speech-component.md) | camel-ibm-watson-text-to-speech | Stable | 4.17 | Synthesize speech from text with IBM Watson Text to Speech, and list or get its voices, custom models and the pronunciation of words. |
| [IBM watsonx.ai](ibm-watsonx-ai-component.md) | camel-ibm-watsonx-ai | Stable | 4.18 | Generate text, chat, embed, rerank and tokenize text, extract and classify documents, detect harmful content and forecast time series with the foundation models and deployments of IBM watsonx.ai. |
| [IBM watsonx.data](ibm-watsonx-data-component.md) | camel-ibm-watsonx-data | Stable | 4.19 | Manage the catalogs, schemas, tables, engines and storage registrations of an IBM watsonx.data lakehouse. |
| [Iggy](iggy-component.md) | camel-iggy | Preview | 4.17 | Send messages to and receive messages from topics of the Apache Iggy message streaming platform. |
| [Ignite](ignite-summary.md) | camel-ignite |  | 2.17 |  |
| [Ignite Cache](ignite-cache-component.md) | camel-ignite | Stable | 2.17 | Perform cache operations on an Ignite cache or consume changes from a continuous query. |
| [Ignite Compute](ignite-compute-component.md) | camel-ignite | Stable | 2.17 | Run compute operations on an Ignite cluster. |
| [Ignite Events](ignite-events-component.md) | camel-ignite | Stable | 2.17 | Receive the events that the local Ignite node records, such as cache, task and discovery events. |
| [Ignite ID Generator](ignite-idgen-component.md) | camel-ignite | Stable | 2.17 | Generate unique IDs from an Ignite atomic sequence that the nodes of the cluster share. |
| [Ignite Messaging](ignite-messaging-component.md) | camel-ignite | Stable | 2.17 | Send and receive messages from an Ignite topic. |
| [Ignite Queues](ignite-queue-component.md) | camel-ignite | Stable | 2.17 | Add, take and inspect the elements of a distributed Ignite queue. |
| [Ignite Sets](ignite-set-component.md) | camel-ignite | Stable | 2.17 | Add, remove and inspect the elements of a distributed Ignite set. |
| [Infinispan](infinispan-component.md) | camel-infinispan | Stable | 2.13 | Read and write the entries of caches on a remote Infinispan server with the Hot Rod client, and receive their events. |
| [Infinispan Embedded](infinispan-embedded-component.md) | camel-infinispan-embedded | Stable | 2.13 | Read and write the entries of caches of an Infinispan cache manager embedded in the application, and receive their events. |
| [InfluxDB](influxdb-component.md) | camel-influxdb | Stable | 2.18 | Write points to and run queries on InfluxDB v1, a time series database. |
| [InfluxDB2](influxdb2-component.md) | camel-influxdb2 | Stable | 3.20 | Write time series data to InfluxDB 2.x. |
| [JCache](jcache-component.md) | camel-jcache | Stable | 2.17 | Put, get and remove the entries of a JSR-107 (JCache) cache, and receive its cache entry events. |
| [JCR](jcr-component.md) | camel-jcr | Stable | 1.3 | Store and read nodes in a JCR (Java Content Repository) and receive its observation events. |
| [JDBC](jdbc-component.md) | camel-jdbc | Stable | 1.2 | Execute the SQL statement of the message body on a database through a JDBC DataSource. |
| [Jetty](jetty-component.md) | camel-jetty | Stable | 1.2 | Expose HTTP endpoints using Jetty 12. |
| [JGroups](jgroups-component.md) | camel-jgroups | Stable | 2.13 | Exchange messages with JGroups clusters. |
| [JGroups raft](jgroups-raft-component.md) | camel-jgroups-raft | Stable | 2.24 | Append data to the replicated log of a JGroups-raft cluster, and receive the leader and follower role changes of the local member. |
| [Jira](jira-component.md) | camel-jira | Stable | 3.0 | Create, update and query issues in Atlassian Jira, and poll Jira for new issues, new comments and changed fields. |
| [JMS](jms-component.md) | camel-jms | Stable | 1.0 | Send and receive messages to/from JMS message brokers. |
| [JMX](jmx-component.md) | camel-jmx | Stable | 2.6 | Receive the notifications of an MBean on a local or remote MBean server, or of a JMX monitor that observes an MBean attribute. |
| [JOLT](jolt-component.md) | camel-jolt | Stable | 2.16 | Transform JSON to JSON with a JOLT specification. |
| [JOOQ](jooq-component.md) | camel-jooq | Stable | 3.0 | Store and consume jOOQ records in an SQL database, and run jOOQ or plain SQL queries. |
| [JPA](jpa-component.md) | camel-jpa | Stable | 1.0 | Store and retrieve Java objects from databases using Java Persistence API (JPA). |
| [JSLT](jslt-component.md) | camel-jslt | Stable | 3.1 | Query or transform JSON payloads using JSLT. |
| [JSON Schema Validator](json-validator-component.md) | camel-json-validator | Stable | 2.20 | Validate the JSON in the message body or in a header against a JSON Schema, with the NetworkNT JSON Schema Validator. |
| [JSONata](jsonata-component.md) | camel-jsonata | Stable | 3.5 | Transform JSON data with a JSONata expression. |
| [JT400](jt400-component.md) | camel-jt400 | Stable | 1.5 | Send and receive data queue entries and message queue messages, and call programs and service programs, on an IBM i system (formerly AS/400 and iSeries). |
| [JTE](jte-component.md) | camel-jte | Stable | 4.4 | Transform messages using a Java based template engine (JTE). |
| [Kafka](kafka-component.md) | camel-kafka | Stable | 2.13 | Send and receive messages to/from an Apache Kafka broker. |
| [Kafka Share](kafka-share-component.md) | camel-kafka-share | Preview | 4.23 | Consume messages from Apache Kafka topics as a queue, using a share group. |
| [Keycloak](keycloak-component.md) | camel-keycloak | Stable | 4.15 | Manage the realms, users, roles, groups, clients and other resources of Keycloak with its Admin API, and receive Keycloak user and admin events. |
| [Knative](knative-component.md) | camel-knative | Stable | 3.15 | Send events to and receive events from Knative brokers, channels and services as CloudEvents over HTTP. |
| [Knative Http](knative-http-component.md) | camel-knative-http | Stable | 3.15 | Camel Knative HTTP |
| [KServe](kserve-component.md) | camel-kserve | Stable | 4.10 | Send inference requests to an AI model server over the KServe Open Inference Protocol v2 gRPC API, and check the readiness, liveness and metadata of the server and its models. |
| [Kubernetes](kubernetes-summary.md) | camel-kubernetes |  | 2.17 |  |
| [Kubernetes ConfigMap](kubernetes-config-maps-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes ConfigMaps and get notified on ConfigMap changes. |
| [Kubernetes Cronjob](kubernetes-cronjob-component.md) | camel-kubernetes | Stable | 4.3 | Perform operations on Kubernetes CronJobs. |
| [Kubernetes Custom Resources](kubernetes-custom-resources-component.md) | camel-kubernetes | Stable | 3.7 | Perform operations on Kubernetes Custom Resources and get notified on Custom Resource changes. |
| [Kubernetes Deployments](kubernetes-deployments-component.md) | camel-kubernetes | Stable | 2.20 | Perform operations on Kubernetes Deployments and get notified on Deployment changes. |
| [Kubernetes Event](kubernetes-events-component.md) | camel-kubernetes | Stable | 3.20 | Perform operations on Kubernetes Events and get notified on Event changes. |
| [Kubernetes HPA](kubernetes-hpa-component.md) | camel-kubernetes | Stable | 2.23 | Perform operations on Kubernetes Horizontal Pod Autoscalers (HPA) and get notified on HPA changes. |
| [Kubernetes Job](kubernetes-job-component.md) | camel-kubernetes | Stable | 2.23 | Perform operations on Kubernetes Jobs. |
| [Kubernetes Namespaces](kubernetes-namespaces-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Namespaces and get notified on Namespace changes. |
| [Kubernetes Nodes](kubernetes-nodes-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Nodes and get notified on Node changes. |
| [Kubernetes Persistent Volume](kubernetes-persistent-volumes-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Persistent Volumes. |
| [Kubernetes Persistent Volume Claim](kubernetes-persistent-volumes-claims-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Persistent Volume Claims. |
| [Kubernetes Pods](kubernetes-pods-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Pods and get notified on Pod changes. |
| [Kubernetes Replication Controller](kubernetes-replication-controllers-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Replication Controllers and get notified on Replication Controller changes. |
| [Kubernetes Resources Quota](kubernetes-resources-quota-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Resource Quotas. |
| [Kubernetes Secrets](kubernetes-secrets-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Secrets. |
| [Kubernetes Service Account](kubernetes-service-accounts-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Service Accounts. |
| [Kubernetes Services](kubernetes-services-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on Kubernetes Services and get notified on Service changes. |
| [Kudu](kudu-component.md) | camel-kudu | Stable | 3.0 | Insert, update, upsert, delete and scan rows of Apache Kudu tables, and create tables. |
| [LangChain4j Agent](langchain4j-agent-component.md) | camel-langchain4j-agent | Preview | 4.14 | Send a message to an AI agent of LangChain4j, which can call Camel routes and MCP servers as tools, and return its answer. |
| [LangChain4j Chat](langchain4j-chat-component.md) | camel-langchain4j-chat | Stable | 4.5 | Send a message, a prompt template filled with variables, or a conversation to a chat model of LangChain4j and return its answer as text. |
| [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) | camel-langchain4j-embeddingstore | Stable | 4.14 | Add, remove and search embeddings in a LangChain4j embedding store (a vector database). |
| [LangChain4j Embeddings](langchain4j-embeddings-component.md) | camel-langchain4j-embeddings | Stable | 4.5 | Compute the embedding of a text, or of a List of texts, with an embedding model of LangChain4j, to store in a vector database or to search one by similarity. |
| [LangChain4j Ingest](langchain4j-ingest-component.md) | camel-langchain4j-ingest | Preview | 4.23 | Ingest documents into a LangChain4j EmbeddingStore: the message body is split into text segments, or taken whole as media, embedded with an EmbeddingModel and stored. |
| [LangChain4j Web Search](langchain4j-web-search-component.md) | camel-langchain4j-web-search | Stable | 4.8 | Search the web with a LangChain4j web search engine, such as Tavily or Google Custom Search. |
| [LDAP](ldap-component.md) | camel-ldap | Stable | 1.5 | Perform searches on LDAP servers. |
| [LDIF](ldif-component.md) | camel-ldif | Stable | 2.20 | Apply the changes of an LDIF message body to an LDAP server. |
| [LLM Integration Guide](ai-llm-integration-guide.md) |  |  |  |  |
| [Lucene](lucene-component.md) | camel-lucene | Stable | 2.2 | Index messages into an Apache Lucene index and search the index with Lucene queries. |
| [Lumberjack](lumberjack-component.md) | camel-lumberjack | Stable | 2.18 | Receive log events from Elastic Beats, such as Filebeat, and other clients of the Lumberjack protocol. |
| [Mail](mail-component.md) | camel-mail | Stable | 1.0 | Send emails with SMTP and receive emails by polling a mailbox with IMAP or POP3. |
| [MapStruct](mapstruct-component.md) | camel-mapstruct | Stable | 3.19 | Convert the message body to another Java type with the MapStruct mappers found on the classpath. |
| [Master](master-component.md) | camel-master | Stable | 2.20 | Consume from an endpoint on only one node of a cluster at a time, with automatic failover to another node when that node loses the leadership. |
| [Metrics](metrics-component.md) | camel-metrics | Stable | 2.14 | Update counters, gauges, histograms, meters and timers of a Dropwizard Metrics registry from Camel routes. |
| [Micrometer](micrometer-component.md) | camel-micrometer | Stable | 2.22 | Collect various metrics directly from Camel routes using the Micrometer library. |
| [Microsoft Teams](microsoft-teams-component.md) | camel-microsoft-teams | Preview | 4.25 | Receive the new messages of a Microsoft Teams channel and post messages to it. |
| [Milvus](milvus-component.md) | camel-milvus | Stable | 4.5 | Create collections and indexes, and insert, upsert, delete, search and query entities in the Milvus vector database. |
| [Mina](mina-component.md) | camel-mina | Stable | 2.10 | Send and receive data over TCP or UDP sockets, or over a pipe within the same JVM, with Apache MINA 2.x. |
| [MINA SFTP](mina-sftp-component.md) | camel-mina-sftp | Stable | 4.18 | Upload and download files to/from SFTP servers using Apache MINA SSHD. |
| [Minio](minio-component.md) | camel-minio | Stable-deprecated | 3.5 | Store and retrieve objects in MinIO or another Amazon S3 compatible object storage. |
| [MLLP](mllp-component.md) | camel-mllp | Stable | 2.17 | Send and receive HL7 messages over TCP with the MLLP (Minimal Lower Layer Protocol) framing. |
| [MongoDB](mongodb-component.md) | camel-mongodb | Stable | 2.19 | Insert, query, update and delete documents in MongoDB collections, and receive new documents or change events from a collection. |
| [MongoDB GridFS](mongodb-gridfs-component.md) | camel-mongodb-gridfs | Stable | 2.18 | Store, read and remove files in a MongoDB GridFS bucket, and receive the files that are uploaded to it. |
| [MTConnect](mtconnect-component.md) | camel-mtconnect | Preview | 4.24 | Receive the observations of an MTConnect agent through its streaming sample request or by polling it, one message per observation, or send the probe, current, sample and asset requests on demand. |
| [Mustache](mustache-component.md) | camel-mustache | Stable | 2.12 | Render a Mustache template with the data of the message and use the text it writes as the new message body. |
| [MVEL](mvel-component.md) | camel-mvel | Stable | 2.12 | Transform messages using an MVEL template. |
| [MyBatis](mybatis-component.md) | camel-mybatis | Stable | 2.7 | Query, insert, update or delete rows in a relational database, or poll it for rows, with MyBatis mapped statements. |
| [MyBatis Bean](mybatis-bean-component.md) | camel-mybatis | Stable | 2.22 | Call a method of a MyBatis mapper interface to query, insert, update or delete rows in a relational database. |
| [Nats](nats-component.md) | camel-nats | Stable | 2.17 | Send and receive messages with the NATS messaging system, including JetStream streams. |
| [Neo4j](neo4j-component.md) | camel-neo4j | Stable | 4.10 | Create, find and delete nodes in a Neo4j graph database, run Cypher queries, and store and search vector embeddings in a Neo4j vector index. |
| [Netty](netty-component.md) | camel-netty | Stable | 2.14 | Send and receive data over TCP or UDP sockets with Netty 4.x. |
| [Netty HTTP](netty-http-component.md) | camel-netty-http | Stable | 2.14 | Expose HTTP endpoints and send requests to HTTP servers, using Netty. |
| [OAI-PMH](oaipmh-component.md) | camel-oaipmh | Stable | 3.5 | Harvest records and metadata from a repository with the OAI-PMH protocol. |
| [OData](odata-component.md) | camel-odata | Preview | 4.23 | Read, create, update and delete the entities of an OData V4 service over HTTP, using JSON. |
| [Olingo2](olingo2-component.md) | camel-olingo2 | Stable-deprecated | 2.14 | Read and change the resources of an OData 2.0 service with Apache Olingo. |
| [Olingo4](olingo4-component.md) | camel-olingo4 | Stable-deprecated | 2.19 | Read, create, update and delete the resources of OData 4.0 services using the Apache Olingo client. |
| [OPA](opa-component.md) | camel-opa | Preview | 4.23 | Evaluate an Open Policy Agent (OPA) policy decision for each message and set the allow or deny verdict in headers. |
| [OPC UA Browser](milo-browse-component.md) | camel-milo | Stable | 3.15 | Browse the nodes of an OPC UA server and the references between them. |
| [OPC UA Client](milo-client-component.md) | camel-milo | Stable | 2.19 | Read, write and monitor the values of nodes, and call methods, on an OPC UA server. |
| [OPC UA Server](milo-server-component.md) | camel-milo | Stable | 2.19 | Expose values as variable nodes of an embedded OPC UA server, which OPC UA clients can read and write. |
| [OpenAI](openai-component.md) | camel-openai | Stable | 4.17 | Send chat, Responses API, embeddings, audio, image, moderation and batch requests to OpenAI or an OpenAI-compatible server with the OpenAI Java SDK, and receive OpenAI webhook events. |
| [OpenFeature](openfeature-component.md) | camel-openfeature | Preview | 4.23 | Evaluate feature flags through the OpenFeature API, with flagd or any other OpenFeature provider. |
| [OpenFGA](openfga-component.md) | camel-openfga | Preview | 4.23 | Check authorization against an OpenFGA store, list and read its relationships, and write or delete relationship tuples. |
| [OpenSearch](opensearch-component.md) | camel-opensearch | Stable | 4.0 | Index, update, get, search and delete documents and indices in OpenSearch with the OpenSearch Java client. |
| [OpenShift Build Config](openshift-build-configs-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on OpenShift Build Configs. |
| [OpenShift Builds](openshift-builds-component.md) | camel-kubernetes | Stable | 2.17 | Perform operations on OpenShift Builds. |
| [OpenShift Deployment Configs](openshift-deploymentconfigs-component.md) | camel-kubernetes | Stable | 3.18 | Perform operations on OpenShift Deployment Configs and get notified on Deployment Config changes. |
| [OpenStack](openstack-summary.md) | camel-openstack |  | 2.19 |  |
| [OpenStack Cinder](openstack-cinder-component.md) | camel-openstack | Stable-deprecated | 2.19 | Manage volumes and volume snapshots in OpenStack Cinder block storage. |
| [OpenStack Glance](openstack-glance-component.md) | camel-openstack | Stable-deprecated | 2.19 | Manage virtual machine images in OpenStack Glance. |
| [OpenStack Keystone](openstack-keystone-component.md) | camel-openstack | Stable-deprecated | 2.19 | Manage regions, domains, projects, users and groups in the OpenStack Keystone identity service. |
| [OpenStack Neutron](openstack-neutron-component.md) | camel-openstack | Stable-deprecated | 2.19 | Manage networks, subnets, ports and routers in OpenStack Neutron. |
| [OpenStack Nova](openstack-nova-component.md) | camel-openstack | Stable-deprecated | 2.19 | Manage servers, flavors and key pairs in OpenStack Nova compute. |
| [OpenStack Swift](openstack-swift-component.md) | camel-openstack | Stable-deprecated | 2.19 | Store and retrieve objects and manage containers in OpenStack Swift object storage. |
| [OpenTelemetry Metrics](opentelemetry-metrics-component.md) | camel-opentelemetry-metrics | Stable | 4.17 | Record OpenTelemetry metrics (counters, distribution summaries and timers) from Camel routes. |
| [OptaPlanner](optaplanner-component.md) | camel-optaplanner | Stable | 2.13 | Solve planning problems with OptaPlanner. |
| [Paho](paho-component.md) | camel-paho | Stable-deprecated | 2.16 | Send and receive messages to and from MQTT 3.1 and 3.1.1 brokers using the Eclipse Paho MQTT client. |
| [Paho MQTT 5](paho-mqtt5-component.md) | camel-paho-mqtt5 | Stable | 3.8 | Send and receive messages to and from MQTT 5 brokers using the Eclipse Paho MQTT v5 client. |
| [PDF](pdf-component.md) | camel-pdf | Stable | 2.16 | Create PDF documents from text, append text to PDF documents, merge PDF files or extract the text of PDF documents. |
| [PGVector](pgvector-component.md) | camel-pgvector | Stable | 4.19 | Store, delete and search vector embeddings in a PostgreSQL table with the pgvector extension. |
| [Pinecone](pinecone-component.md) | camel-pinecone | Stable | 4.6 | Create and delete indexes and collections, and upsert, update, fetch, query and delete vectors in the Pinecone vector database. |
| [Platform HTTP](platform-http-component.md) | camel-platform-http | Stable | 3.0 | Expose HTTP endpoints using the HTTP server available in the current platform. |
| [PLC4X](plc4x-component.md) | camel-plc4x | Stable | 3.20 | Read tags from and write tags to Programmable Logic Controllers (PLC) with Apache PLC4X. |
| [PostgreSQL Event](pgevent-component.md) | camel-pgevent | Stable | 2.15 | Send and receive notifications on a PostgreSQL channel with the LISTEN and NOTIFY commands. |
| [PostgreSQL Replication Slot](pg-replication-slot-component.md) | camel-pg-replication-slot | Stable | 3.0 | Receive the changes of a PostgreSQL database from a logical replication slot. |
| [PQC Algorithms](pqc-component.md) | camel-pqc | Stable | 4.12 | Sign and verify messages, encapsulate and extract secret keys, and manage keys with post-quantum cryptography (PQC) algorithms. |
| [Printer](lpr-component.md) | camel-printer | Stable | 2.1 | Send documents as print jobs to local or network printers by using the Java Print Service API. |
| [Properties](properties-component.md) | camel-base | Stable | 2.3 | The properties component is used for property placeholders in your Camel application, such as endpoint URIs. |
| [PubNub](pubnub-component.md) | camel-pubnub | Stable | 2.19 | Send and receive messages over PubNub channels. |
| [Pulsar](pulsar-component.md) | camel-pulsar | Stable | 2.24 | Send and receive messages to/from Apache Pulsar topics. |
| [Qdrant](qdrant-component.md) | camel-qdrant | Stable | 4.5 | Create, inspect and delete collections, and upsert, retrieve, delete and search points in the Qdrant vector database. |
| [Quartz](quartz-component.md) | camel-quartz | Stable | 2.12 | Generate messages on a schedule using the cron and simple triggers of the Quartz Scheduler. |
| [QuickFix](quickfix-component.md) | camel-quickfix | Stable | 2.1 | Send and receive Financial Information eXchange (FIX) messages over the FIX sessions of an embedded QuickFIX/J engine. |
| [Reactive Streams](reactive-streams-component.md) | camel-reactive-streams | Stable | 2.19 | Exchange messages with Reactive Streams Publishers and Subscribers, such as those of Reactor or RxJava, with backpressure. |
| [REST OpenApi](rest-openapi-component.md) | camel-rest-openapi | Stable | 3.1 | Call the operations of a REST API described by an OpenAPI 3.x specification, or serve the operations of a specification by routing each request to the route of its operationId. |
| [REST Postman](rest-postman-component.md) | camel-rest-postman | Preview | 4.23 | Call the REST APIs described by a Postman Collection, or serve its requests as a contract-first REST service. |
| [Robot Framework](robotframework-component.md) | camel-robotframework | Stable | 3.0 | Run Robot Framework test suites, passing the message body, headers and variables to the test cases as Robot Framework variables. |
| [RocketMQ](rocketmq-component.md) | camel-rocketmq | Stable | 3.20 | Send messages to and receive messages from Apache RocketMQ topics. |
| [RSS](rss-component.md) | camel-rss | Stable | 2.0 | Poll an RSS feed and receive its entries as ROME SyndFeed objects. |
| [Saga](saga-component.md) | camel-saga | Stable | 2.21 | Complete or compensate the saga that an exchange takes part in through the Saga EIP. |
| [Salesforce](salesforce-component.md) | camel-salesforce | Stable | 2.12 | Send requests to the Salesforce REST, Bulk and Apex APIs, publish events with the Pub/Sub API, and receive events from the Streaming and Pub/Sub APIs. |
| [SAP NetWeaver](sap-netweaver-component.md) | camel-sap-netweaver | Stable | 2.12 | Send HTTP GET requests to SAP NetWeaver Gateway OData services. |
| [Schematron](schematron-component.md) | camel-schematron | Stable | 2.15 | Validate XML payloads against ISO Schematron rules and report the result in SVRL. |
| [SCP](scp-component.md) | camel-jsch | Stable | 2.10 | Copy files to remote hosts using the secure copy protocol (SCP). |
| [ServiceNow](servicenow-component.md) | camel-servicenow | Stable | 2.18 | Query and change records, attachments, import sets and service catalog items of a ServiceNow instance through its REST API. |
| [Servlet](servlet-component.md) | camel-servlet | Stable | 2.0 | Receive HTTP requests through a CamelHttpTransportServlet that runs in a Jakarta Servlet container, and reply to them. |
| [SFTP](sftp-component.md) | camel-ftp | Stable | 1.1 | Upload files to and download files from SFTP servers (the SSH File Transfer Protocol). |
| [Shell](shell-component.md) | camel-shell | Stable | 4.21 | Receive the lines a user types at an interactive terminal prompt and print the reply of the route to the terminal. |
| [Simple JMS](sjms-component.md) | camel-sjms | Stable | 2.11 | Send messages to and receive messages from a JMS queue or topic using the plain JMS 1.1 API, without Spring JMS. |
| [Simple JMS2](sjms2-component.md) | camel-sjms2 | Stable | 2.19 | Send messages to and receive messages from a JMS queue or topic using the plain JMS 2.x API, without Spring JMS. |
| [Slack](slack-component.md) | camel-slack | Stable | 2.16 | Send messages to a Slack channel or user, and receive the new messages of a Slack conversation. |
| [SMB](smb-component.md) | camel-smb | Stable | 4.3 | Read and write files to Server Message Block (SMB) file shares. |
| [Smooks](smooks-component.md) | camel-smooks | Stable | 4.7 | Transform, route and bind XML and non-XML data, such as EDI, CSV, JSON and YAML, with Smooks. |
| [SMPP](smpp-component.md) | camel-smpp | Stable | 2.2 | Send and receive SMS messages through an SMSC (Short Message Service Center) with the SMPP protocol. |
| [SNMP](snmp-component.md) | camel-snmp | Stable | 2.1 | Poll and walk SNMP (Simple Network Management Protocol) devices, and send and receive SNMP traps. |
| [Solr](solr-component.md) | camel-solr | Stable | 4.8 | Index, search and delete documents in Apache Solr. |
| [SPIFFE](spiffe-component.md) | camel-spiffe | Preview | 4.23 | Fetch and validate SPIFFE workload identity (X.509-SVID and JWT-SVID) from the SPIFFE Workload API. |
| [Splunk HEC](splunk-hec-component.md) | camel-splunk-hec | Stable | 3.3 | Send events to Splunk using the HTTP Event Collector (HEC). |
| [Spring](spring-summary.md) | camel-spring |  |  |  |
| [Spring AI Chat](spring-ai-chat-component.md) | camel-spring-ai-chat | Stable | 4.17 | Send prompts to a chat model through the Spring AI ChatClient and return the answer of the model. |
| [Spring AI Embeddings](spring-ai-embeddings-component.md) | camel-spring-ai-embeddings | Stable | 4.17 | Compute embedding vectors of text with a Spring AI EmbeddingModel. |
| [Spring AI Image](spring-ai-image-component.md) | camel-spring-ai-image | Stable | 4.19 | Generate images from a text prompt with a Spring AI ImageModel. |
| [Spring AI Vector Store](spring-ai-vector-store-component.md) | camel-spring-ai-vector-store | Stable | 4.17 | Store, delete and search documents in a vector database with Spring AI. |
| [Spring Batch](spring-batch-component.md) | camel-spring-batch | Stable | 2.10 | Launch Spring Batch jobs, with the message headers as the job parameters. |
| [Spring Event](spring-event-component.md) | camel-spring | Stable | 1.4 | Publish and receive the Spring ApplicationEvents of the Spring ApplicationContext. |
| [Spring JDBC](spring-jdbc-component.md) | camel-spring-jdbc | Stable | 3.10 | Execute the SQL statement of the message body on a database through a JDBC DataSource, using the connection of the current Spring transaction when there is one. |
| [Spring LDAP](spring-ldap-component.md) | camel-spring-ldap | Stable | 2.11 | Search, add, modify and delete entries of an LDAP directory, and authenticate users against it, through a Spring LDAP LdapTemplate. |
| [Spring RabbitMQ](spring-rabbitmq-component.md) | camel-spring-rabbitmq | Stable | 3.8 | Send and receive messages from RabbitMQ using Spring AMQP. |
| [Spring Redis](spring-redis-component.md) | camel-spring-redis | Stable | 2.11 | Send commands to Redis and receive the messages of Redis Pub/Sub channels, using Spring Data Redis. |
| [Spring WebService](spring-ws-component.md) | camel-spring-ws | Stable | 2.6 | Expose SOAP services, or send requests to SOAP services, using Spring Web Services. |
| [SQL](sql-component.md) | camel-sql | Stable | 1.4 | Perform SQL queries using Spring JDBC. |
| [SQL Stored Procedure](sql-stored-component.md) | camel-sql | Stable | 2.17 | Perform SQL queries as a JDBC Stored Procedures using Spring JDBC. |
| [SSH](ssh-component.md) | camel-ssh | Stable | 2.10 | Execute commands on remote hosts using SSH. |
| [State Store](state-store-component.md) | camel-state-store | Preview | 4.23 | Store, get and delete key-value entries in a pluggable KeyValueRepository, such as an in-memory store or a shared cache. |
| [StAX](stax-component.md) | camel-stax | Stable | 2.9 | Parse XML payloads with a StAX reader and send the parse events to a SAX ContentHandler. |
| [Stitch](stitch-component.md) | camel-stitch | Stable | 3.8 | Send batches of records to the Stitch Import API, which loads them into a table of the destination data warehouse. |
| [String Template](string-template-component.md) | camel-stringtemplate | Stable | 1.2 | Render a StringTemplate (ST4) template with the data of the message and use the text it writes as the new message body. |
| [Stripe](stripe-component.md) | camel-stripe | Preview | 4.17 | Create, retrieve, update, delete and list Stripe objects, such as customers, payment intents and subscriptions. |
| [Tahu](tahu-summary.md) | camel-tahu | Preview | 4.8 | Sparkplug B Edge Node and Host Application support over MQTT using Eclipse Tahu |
| [Tahu Edge Node / Device](tahu-edge-component.md) | camel-tahu | Stable | 4.8 | Publish the Sparkplug B messages of Edge Nodes and Devices to MQTT servers using Eclipse Tahu. |
| [Tahu Host Application](tahu-host-component.md) | camel-tahu | Stable | 4.8 | Receive Sparkplug B messages and metrics from MQTT servers as a Host Application using Eclipse Tahu. |
| [Telegram](telegram-component.md) | camel-telegram | Stable | 2.18 | Send and receive messages using the Telegram Bot API. |
| [TensorFlow Serving](tensorflow-serving-component.md) | camel-tensorflow-serving | Stable | 4.10 | Run inference on the models of a TensorFlow Serving model server over gRPC, and get their status and metadata. |
| [Thrift](thrift-component.md) | camel-thrift | Stable | 2.20 | Call and expose remote procedures (RPC) of Apache Thrift services. |
| [Thymeleaf](thymeleaf-component.md) | camel-thymeleaf | Stable | 4.1 | Transform messages using a Thymeleaf template. |
| [Tika](tika-component.md) | camel-tika | Stable | 2.19 | Detect the media type of documents, or parse them to extract their content and metadata, using Apache Tika. |
| [Twilio](twilio-component.md) | camel-twilio | Stable | 2.20 | Send SMS and MMS messages, make phone calls and manage the resources of a Twilio account, such as phone numbers, recordings and SIP domains, with the Twilio REST API. |
| [Twitter Direct Message](twitter-directmessage-component.md) | camel-twitter | Stable-deprecated | 2.10 | Send and receive Twitter direct messages. |
| [Twitter Search](twitter-search-component.md) | camel-twitter | Stable-deprecated | 2.10 | Search for tweets with the Twitter search API. |
| [Twitter Timeline](twitter-timeline-component.md) | camel-twitter | Stable-deprecated | 2.10 | Post tweets and receive the tweets of a home, mentions, user or list timeline. |
| [TypeSafe AI](typesafe-ai-component.md) | camel-typesafe-ai | Preview | 4.23 | Ask the TypeSafe AI decision API yes/no, choice and score questions about text or JSON data. |
| [Undertow](undertow-component.md) | camel-undertow | Stable | 2.16 | Expose HTTP and WebSocket endpoints, and send requests to HTTP servers or messages to the connected WebSocket peers. |
| [Velocity](velocity-component.md) | camel-velocity | Stable | 1.2 | Render a Velocity template with the data of the message and use the text it writes as the new message body. |
| [Vert.x](vertx-component.md) | camel-vertx | Stable | 2.12 | Send and receive messages to and from an address on the Vert.x event bus. |
| [Vert.x HTTP Client](vertx-http-component.md) | camel-vertx-http | Stable | 3.5 | Send requests to external HTTP servers using Vert.x |
| [Vert.x MQTT](vertx-mqtt-component.md) | camel-vertx-mqtt | Preview | 4.24 | Send and receive messages with an MQTT 3.1.1 or MQTT 5 broker, using the Vert.x MQTT client. |
| [Vert.x WebSocket](vertx-websocket-component.md) | camel-vertx-websocket | Stable | 3.5 | Receive and send WebSocket messages with Vert.x, as a WebSocket server or as a client of a remote WebSocket server. |
| [Weather](weather-component.md) | camel-weather | Stable | 2.12 | Query the current weather and weather forecasts from OpenWeatherMap. |
| [weaviate](weaviate-component.md) | camel-weaviate | Stable | 4.12 | Create and delete collections, and create, update, delete, fetch, search and count objects in a Weaviate vector database. |
| [Web3j Ethereum Blockchain](web3j-component.md) | camel-web3j | Stable | 2.22 | Call the JSON-RPC API of an Ethereum node with web3j, and receive new blocks, transactions and logs from it. |
| [Webhook](webhook-component.md) | camel-webhook | Stable | 3.0 | Receive the push notifications of a webhook provider over HTTP for a Camel component that supports webhooks. |
| [WhatsApp](whatsapp-component.md) | camel-whatsapp | Stable | 3.19 | Send messages to WhatsApp, and receive its events in webhook mode. |
| [WordPress](wordpress-component.md) | camel-wordpress | Stable | 2.21 | Read, create, update and delete the posts and users of a WordPress site with the WordPress REST API. |
| [Workday](workday-component.md) | camel-workday | Stable | 3.1 | Read custom reports through Workday Report-as-a-Service (RaaS) and resources of the Workday REST API. |
| [XChange](xchange-component.md) | camel-xchange | Stable | 2.21 | Query the market data, the currency metadata and the account data of cryptocurrency exchanges with XChange. |
| [XJ](xj-component.md) | camel-xj | Stable | 3.0 | Transform JSON to XML and XML to JSON with an XSLT stylesheet. |
| [XML Security Sign](xmlsecurity-sign-component.md) | camel-xmlsecurity | Stable | 2.12 | Sign an XML document or plain text with an enveloped, enveloping or detached XML signature. |
| [XML Security Verify](xmlsecurity-verify-component.md) | camel-xmlsecurity | Stable | 2.12 | Verify the XML signatures of an XML document and return the signed content. |
| [XMPP](xmpp-component.md) | camel-xmpp | Stable | 1.0 | Send and receive XMPP (Jabber) messages, in private chats and in multi-user chat rooms. |
| [XQuery](xquery-component.md) | camel-saxon | Stable | 1.0 | Query and/or transform XML payloads using XQuery and Saxon. |
| [Zendesk](zendesk-component.md) | camel-zendesk | Stable | 2.19 | Manage tickets, users, organizations and other resources of Zendesk Support through the Zendesk REST API. |
| [ZooKeeper](zookeeper-component.md) | camel-zookeeper | Stable | 2.9 | Read, write, delete and watch the znodes of an Apache ZooKeeper cluster. |
| [ZooKeeper Master](zookeeper-master-component.md) | camel-zookeeper-master | Stable | 2.19 | Run the consumer of an endpoint on only one node of a cluster, the master elected with ZooKeeper, with failover to another node when the master goes away. |