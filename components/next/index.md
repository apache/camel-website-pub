# Components Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of all Camel components.

# Components

## Core Components

Below is the list of core components that are provided by Apache Camel.

Number of Core Components: 30 in 27 JAR artifacts (0 deprecated)

  
| Component | Description | Status |
| --- | --- | --- |
| [Bean](bean-component.md) `camel-bean` | Invoke a method of a Java bean, looked up by name in the Camel registry or created from a class name. (Core, Script) | Stable, since 1.0 |
| [Browse](browse-component.md) `camel-browse` | Keep the messages sent to the endpoint in memory, so that tests, tools and the developer console can browse them. (Core, Monitoring) | Stable, since 1.3 |
| [Class](class-component.md) `camel-bean` | Invoke a method of a Java bean given by its fully qualified class name. (Core, Script) | Stable, since 2.4 |
| [Control Bus](controlbus-component.md) `camel-controlbus` | Manage and monitor Camel routes. (Core, Monitoring) | Stable, since 2.11 |
| [Data Format](dataformat-component.md) `camel-dataformat` | Marshal or unmarshal the message body with a Camel data format, such as JAXB, CSV or JSON. (Core, Transformation) | Stable, since 2.12 |
| [Dataset](dataset-component.md) `camel-dataset` | Send the messages of a DataSet for load and soak testing, and check that the messages received match the DataSet. (Core, Testing) | Stable, since 1.3 |
| [DataSet Test](dataset-test-component.md) `camel-dataset` | Check that the messages received match the expected bodies, which are polled from another endpoint on startup. (Core, Testing) | Stable, since 1.3 |
| [Direct](direct-component.md) `camel-direct` | Call another route in the same CamelContext synchronously. (Core, Messaging) | Stable, since 1.0 |
| [Dynamic Router](dynamic-router-component.md) `camel-dynamic-router` | Route exchanges to the subscribers of a channel whose predicates match, where the subscriptions can change at runtime. (Messaging, Core) | Stable, since 3.15 |
| [Event](event-component.md) `camel-event` | Receive the internal events of the CamelContext, such as a route that started or an exchange that failed. (Core, Monitoring) | Stable, since 4.19 |
| [Exec](exec-component.md) `camel-exec` | Execute commands on the underlying operating system. (Core) | Stable, since 2.3 |
| [File](file-component.md) `camel-file` | Read and write files in a directory of the file system. (File, Core) | Stable, since 1.0 |
| [Kamelet](kamelet-component.md) `camel-kamelet` | Send messages to or consume messages from Kamelets, the route templates from which Camel creates a route for each use. (Core) | Stable, since 3.8 |
| [Language](language-component.md) `camel-language` | Execute scripts in any of the languages supported by Camel. (Core, Script) | Stable, since 2.5 |
| [Log Data](log-component.md) `camel-log` | Log the exchanges that pass through a route, or their throughput, with an SLF4J logger. (Core, Monitoring) | Stable, since 1.1 |
| [Mock](mock-component.md) `camel-mock` | Test routes by recording the messages sent to the endpoint and checking them against expectations. (Core, Testing) | Stable, since 1.0 |
| [Once](once-component.md) `camel-once` | Send a single message to the route once, after the route starts, which is useful for development and testing. (Core, Scheduling) | Stable, since 4.17 |
| [Properties](properties-component.md) `camel-base` | The properties component is used for property placeholders in your Camel application, such as endpoint URIs. (Core) | Stable, since 2.3 |
| [Ref](ref-component.md) `camel-ref` | Send messages to, or receive messages from, an endpoint that is looked up by name in the Camel registry. (Core) | Stable, since 1.2 |
| [REST](rest-component.md) `camel-rest` | Expose REST services or call external REST services. (Core, REST) | Stable, since 2.14 |
| [REST API](rest-api-component.md) `camel-rest` | Expose the OpenAPI document of the REST services that are defined with the Rest DSL. (Core, REST) | Stable, since 2.16 |
| [Scheduler](scheduler-component.md) `camel-scheduler` | Generate messages on a schedule, by default at a fixed delay using a java.util.concurrent.ScheduledExecutorService. (Core, Scheduling) | Stable, since 2.15 |
| [SEDA](seda-component.md) `camel-seda` | Call another route in the same CamelContext asynchronously, through an in-memory queue. (Core, Messaging) | Stable, since 1.1 |
| [Stream](stream-component.md) `camel-stream` | Read from System.in, a file or an HTTP URL, and write to System.out, System.err, a file or an output stream in a message header. (File, Core) | Stable, since 1.3 |
| [Stub](stub-component.md) `camel-stub` | Replace any endpoint with an in-memory queue while developing or testing, by adding stub: in front of its URI. (Core, Testing) | Stable, since 2.10 |
| [Timer](timer-component.md) `camel-timer` | Generate messages in specified intervals using java.util.Timer. (Core, Scheduling) | Stable, since 1.0 |
| [Validator](validator-component.md) `camel-validator` | Validate the XML message body, or a header, against an XML schema with the JAXP Validation API. (Core, Validation) | Stable, since 1.1 |
| [Wasm](wasm-component.md) `camel-wasm` | Run Wasm programs (WASI Preview 1 command modules) with the message body as standard input. (Core, Script) | Experimental, since 4.4 |
| [XSLT](xslt-component.md) `camel-xslt` | Transform XML messages with an XSLT stylesheet. (Core, Transformation) | Stable, since 1.3 |
| [XSLT Saxon](xslt-saxon-component.md) `camel-xslt-saxon` | Transform XML messages with an XSLT stylesheet using Saxon, which supports XSLT 3.0. (Core, Transformation) | Stable, since 3.0 |

## Components

Below is the list of non-core components that are provided by Apache Camel.

Number of Non-Core Components: 385 in 324 JAR artifacts (15 deprecated)

  
| Component | Description | Status |
| --- | --- | --- |
| [A2A](a2a-component.md) `camel-a2a` | Expose a route as an agent and call remote agents with the Agent2Agent (A2A) protocol. (AI) | Preview, since 4.21 |
| [ActiveMQ 5.x](activemq-component.md) `camel-activemq` | Send messages to and receive messages from an Apache ActiveMQ Classic 5.x broker with the ActiveMQ Classic JMS client. (Messaging) | Stable, since 1.0 |
| [ActiveMQ 6.x](activemq6-component.md) `camel-activemq6` | Send messages to and consume messages from Apache ActiveMQ Classic 6.x brokers, using the JMS component with the ActiveMQ Classic client. (Messaging) | Stable, since 4.7 |
| [AI Guardrail](ai-guardrail-component.md) `camel-ai-guardrail` | A Camel route that checks the user text before it reaches an AI model, or the answer of the model. (AI) | Preview, since 4.25 |
| [AI Prompt](ai-prompt-component.md) `camel-ai-prompt` | Expose a Camel route as a prompt that MCP clients list and get through the Camel MCP server. (AI) | Preview, since 4.24 |
| [AI Resource](ai-resource-component.md) `camel-ai-resource` | Expose a Camel route as a read-only resource that MCP clients list and read through the Camel MCP server. (AI) | Preview, since 4.23 |
| [AI Tool](ai-tool-component.md) `camel-ai-tool` | Expose a Camel route as a tool that a model calls through a Camel AI producer, or that MCP clients call through the Camel MCP server. (AI) | Preview, since 4.22 |
| [Alibaba EventBridge](alibaba-eventbridge-component.md) `camel-alibaba-eventbridge` | Publish events to Alibaba Cloud EventBridge. (Cloud, Messaging) | Preview, since 4.23 |
| [Alibaba Function Compute (FC)](alibaba-fc-component.md) `camel-alibaba-fc` | Invoke serverless functions on Alibaba Cloud Function Compute (FC). (Cloud, Serverless) | Preview, since 4.23 |
| [Alibaba Key Management Service (KMS)](alibaba-kms-component.md) `camel-alibaba-kms` | Encrypt and decrypt data using Alibaba Cloud Key Management Service (KMS). (Cloud) | Preview, since 4.23 |
| [Alibaba Object Storage Service (OSS)](alibaba-oss-component.md) `camel-alibaba-oss` | Store and retrieve objects in Alibaba Cloud Object Storage Service (OSS). (Cloud) | Preview, since 4.23 |
| [Alibaba Short Message Service (SMS)](alibaba-sms-component.md) `camel-alibaba-sms` | Send SMS messages using Alibaba Cloud Short Message Service (SMS). (Cloud, Messaging) | Preview, since 4.23 |
| [Alibaba Simple Log Service (SLS)](alibaba-sls-component.md) `camel-alibaba-sls` | Write logs, query logs, and list Logstores on Alibaba Cloud Simple Log Service (SLS). (Cloud, Monitoring) | Preview, since 4.23 |
| [Alibaba Simple Message Queue (SMQ)](alibaba-mns-component.md) `camel-alibaba-mns` | Send and receive messages using Alibaba Cloud Simple Message Queue (SMQ, formerly MNS). (Cloud, Messaging) | Preview, since 4.23 |
| [Alibaba Tablestore (OTS)](alibaba-ots-component.md) `camel-alibaba-ots` | Perform row operations on Alibaba Cloud Tablestore (OTS). (Cloud, Database) | Preview, since 4.23 |
| [AMQP](amqp-component.md) `camel-amqp` | Send and receive messages over AMQP 1.0 with the Apache Qpid JMS client. (Messaging) | Stable, since 1.2 |
| [Apicurio Registry](apicurio-registry-component.md) `camel-apicurio-registry` | Manage groups, artifacts and artifact versions in Apicurio Registry 3.x, and poll for new versions of an artifact. (Cloud, API) | Preview, since 4.24 |
| [ArangoDb](arangodb-component.md) `camel-arangodb` | Store, find, update and delete documents, vertices and edges in an ArangoDB database, and run AQL queries. (Database) | Stable, since 3.5 |
| [AS2](as2-component.md) `camel-as2` | Send and receive EDI messages over HTTP with the AS2 protocol (RFC 4130). (File) | Stable, since 2.22 |
| [Asterisk](asterisk-component.md) `camel-asterisk` | Receive events from an Asterisk PBX server and send actions to it over the Asterisk Manager Interface (AMI). (Mobile) | Stable, since 2.18 |
| [Atmosphere Websocket](atmosphere-websocket-component.md) `camel-atmosphere-websocket` | Receive messages from WebSocket clients that connect to a CamelWebSocketServlet with the Atmosphere framework, and send messages to them. (HTTP, Networking) | Stable, since 2.14 |
| [Atom](atom-component.md) `camel-atom` | Poll an Atom feed and receive its entries. (Document) | Stable, since 1.2 |
| [Avro RPC](avro-component.md) `camel-avro-rpc` | Call and expose Apache Avro RPC services over HTTP or Netty. (RPC) | Stable, since 2.10 |
| [AWS Athena](aws2-athena-component.md) `camel-aws2-athena` | Run SQL queries with AWS Athena and read the state and the results of query executions. (Cloud, Database) | Stable, since 3.4 |
| [AWS Bedrock](aws-bedrock-component.md) `camel-aws-bedrock` | Invoke Amazon Bedrock foundation models with the InvokeModel and Converse APIs, and check content with Bedrock guardrails. (AI, Cloud) | Stable, since 4.5 |
| [AWS Bedrock Agent](aws-bedrock-agent-component.md) `camel-aws-bedrock` | Start and list the ingestion jobs that sync a data source into an Amazon Bedrock knowledge base, and poll the status of one. (AI, Cloud) | Stable, since 4.5 |
| [AWS Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md) `camel-aws-bedrock` | Query Amazon Bedrock knowledge bases, and invoke Amazon Bedrock agents, inline agents and flows. (AI, Cloud) | Stable, since 4.5 |
| [AWS CloudTrail](aws-cloudtrail-component.md) `camel-aws-cloudtrail` | Receive the management events of an AWS account from Amazon CloudTrail. (Cloud, Management, Monitoring) | Stable, since 3.19 |
| [AWS CloudWatch](aws2-cw-component.md) `camel-aws2-cw` | Send metric data to Amazon CloudWatch, list metrics and describe alarms. (Cloud, Monitoring) | Stable, since 3.1 |
| [AWS Comprehend](aws2-comprehend-component.md) `camel-aws2-comprehend` | Analyze text with Amazon Comprehend: detect its dominant language, entities, key phrases, sentiment, syntax, personal data (PII) and toxic content, or classify it with a document classifier endpoint. (Cloud, AI) | Stable, since 4.18 |
| [AWS Config Service](aws-config-component.md) `camel-aws-config` | Create, update and delete AWS Config rules and conformance packs, and describe the compliance of the rules. (Cloud, Management) | Stable, since 4.3 |
| [AWS DynamoDB](aws2-ddb-component.md) `camel-aws2-ddb` | Store and retrieve data from AWS DynamoDB. (Cloud, Database) | Stable, since 3.1 |
| [AWS DynamoDB Streams](aws2-ddbstream-component.md) `camel-aws2-ddb` | Receive the change records of a table from AWS DynamoDB Streams. (Cloud, Messaging) | Stable, since 3.1 |
| [AWS Elastic Compute Cloud (EC2)](aws2-ec2-component.md) `camel-aws2-ec2` | Launch, start, stop, reboot, terminate, describe, monitor and tag instances in AWS Elastic Compute Cloud (EC2). (Cloud, Management) | Stable, since 3.1 |
| [AWS Elastic Container Service (ECS)](aws2-ecs-component.md) `camel-aws2-ecs` | Create, describe, list and delete clusters of AWS Elastic Container Service (ECS). (Cloud, Management) | Stable, since 3.1 |
| [AWS Elastic Kubernetes Service (EKS)](aws2-eks-component.md) `camel-aws2-eks` | Create, describe, list and delete clusters of Amazon Elastic Kubernetes Service (EKS). (Cloud, Management) | Stable, since 3.1 |
| [AWS Eventbridge](aws2-eventbridge-component.md) `camel-aws2-eventbridge` | Send events to AWS EventBridge, manage the rules and targets of an event bus, and receive the events of a rule through an Amazon SQS queue. (Cloud, Management) | Stable, since 3.6 |
| [AWS Identity and Access Management (IAM)](aws2-iam-component.md) `camel-aws2-iam` | Manage users, groups, roles, managed policies, access keys and instance profiles in AWS Identity and Access Management (IAM). (Cloud, Management) | Stable, since 3.1 |
| [AWS Key Management Service (KMS)](aws2-kms-component.md) `camel-aws2-kms` | Create, describe, list, enable, disable and schedule the deletion of keys, and encrypt, decrypt and generate data keys, in AWS Key Management Service (KMS). (Cloud, Management) | Stable, since 3.1 |
| [AWS Kinesis](aws2-kinesis-component.md) `camel-aws2-kinesis` | Send records to and receive records from Amazon Kinesis Data Streams. (Cloud, Messaging) | Stable, since 3.2 |
| [AWS Kinesis Firehose](aws2-kinesis-firehose-component.md) `camel-aws2-kinesis` | Send records to Amazon Data Firehose and manage its delivery streams. (Cloud, Messaging) | Stable, since 3.2 |
| [AWS Lambda](aws2-lambda-component.md) `camel-aws2-lambda` | Manage and invoke AWS Lambda functions. (Cloud, Serverless) | Stable, since 3.2 |
| [AWS Managed Streaming for Apache Kafka (MSK)](aws2-msk-component.md) `camel-aws2-msk` | Create, describe, delete and list clusters in Amazon Managed Streaming for Apache Kafka (MSK). (Cloud, Management) | Stable, since 3.1 |
| [AWS MQ](aws2-mq-component.md) `camel-aws2-mq` | Create, describe, update, reboot, delete and list brokers in Amazon MQ. (Cloud, Management) | Stable, since 3.1 |
| [AWS Parameter Store](aws-parameter-store-component.md) `camel-aws-parameter-store` | Manage parameters using AWS Systems Manager (SSM) Parameter Store. (Cloud, Management) | Stable, since 4.17 |
| [AWS Polly](aws2-polly-component.md) `camel-aws2-polly` | Synthesize speech from text or SSML with Amazon Polly, and manage its pronunciation lexicons and speech synthesis tasks. (Cloud, AI) | Stable, since 4.18 |
| [AWS RedshiftData](aws2-redshift-data-component.md) `camel-aws2-redshift` | Run SQL statements and read database metadata in Amazon Redshift through the Amazon Redshift Data API. (Cloud, Serverless, Database, Big Data) | Stable, since 4.1 |
| [AWS Rekognition](aws2-rekognition-component.md) `camel-aws2-rekognition` | Analyze images with Amazon Rekognition: detect faces, labels, moderation labels, text, celebrities and protective equipment, compare and search faces, and manage face collections, users and media analysis jobs. (Cloud, AI) | Stable, since 4.17 |
| [AWS S3 Storage Service](aws2-s3-component.md) `camel-aws2-s3` | Store and retrieve objects from AWS S3 Storage Service. (Cloud, File) | Stable, since 3.2 |
| [AWS S3 Vectors](aws2-s3-vectors-component.md) `camel-aws2-s3-vectors` | Store and query vector embeddings using AWS S3 Vectors with similarity search. (Cloud, AI) | Stable, since 4.17 |
| [AWS Secrets Manager](aws-secrets-manager-component.md) `camel-aws-secrets-manager` | Create, get, list, update, rotate, replicate, delete and restore secrets in AWS Secrets Manager. (Cloud, Management) | Stable, since 3.9 |
| [AWS Security Hub](aws-security-hub-component.md) `camel-aws-security-hub` | Import, query and update security findings in AWS Security Hub. (Cloud, Security) | Stable, since 4.18 |
| [AWS Security Token Service (STS)](aws2-sts-component.md) `camel-aws2-sts` | Get temporary AWS credentials from AWS Security Token Service (STS) by assuming an IAM role or with a session or federation token. (Cloud, Management) | Stable, since 3.5 |
| [AWS Simple Email Service (SES)](aws2-ses-component.md) `camel-aws2-ses` | Send emails through Amazon Simple Email Service (SES). (Cloud, Mail) | Stable, since 3.1 |
| [AWS Simple Notification System (SNS)](aws2-sns-component.md) `camel-aws2-sns` | Publish messages to a topic of Amazon Simple Notification Service (SNS). (Cloud, Messaging, Mobile) | Stable, since 3.1 |
| [AWS Simple Queue Service (SQS)](aws2-sqs-component.md) `camel-aws2-sqs` | Send messages to and receive messages from a queue of Amazon Simple Queue Service (SQS). (Cloud, Messaging) | Stable, since 3.1 |
| [AWS StepFunctions](aws2-step-functions-component.md) `camel-aws2-step-functions` | Manage the state machines and activities of AWS Step Functions, and start, stop and inspect their executions. (Cloud, Serverless) | Stable, since 4.0 |
| [AWS Textract](aws2-textract-component.md) `camel-aws2-textract` | Detect the text of documents and analyze their forms, tables, invoices and receipts with Amazon Textract. (Cloud, Document) | Stable, since 4.15 |
| [AWS Timestream](aws2-timestream-component.md) `camel-aws2-timestream` | Write records to and query the time-series data of Amazon Timestream for LiveAnalytics, and manage its databases, tables, batch load tasks and scheduled queries. (Cloud, Database) | Stable, deprecated, since 4.1 |
| [AWS Transcribe](aws2-transcribe-component.md) `camel-aws2-transcribe` | Transcribe speech in audio and video files in S3 to text with Amazon Transcribe, and manage its custom vocabularies, vocabulary filters and language models. (Cloud, Messaging) | Stable, since 4.15 |
| [AWS Translate](aws2-translate-component.md) `camel-aws2-translate` | Translate text from a source language into a target language with Amazon Translate. (Cloud, Management) | Stable, since 3.1 |
| [Azure CosmosDB](azure-cosmosdb-component.md) `camel-azure-cosmosdb` | Store, read and query items in Azure Cosmos DB, and receive the changes of a container from its change feed. (Cloud, Database) | Stable, since 3.10 |
| [Azure Event Grid](azure-eventgrid-component.md) `camel-azure-eventgrid` | Send events to Azure Event Grid topics. (Cloud, Messaging) | Stable, since 4.17 |
| [Azure Event Hubs](azure-eventhubs-component.md) `camel-azure-eventhubs` | Send events to and receive events from Azure Event Hubs over AMQP. (Cloud, Messaging) | Stable, since 3.5 |
| [Azure Files](azure-files-component.md) `camel-azure-files` | Read files from and write files to a file share in Azure Files. (Cloud, File) | Preview, since 3.22 |
| [Azure Functions](azure-functions-component.md) `camel-azure-functions` | Invoke and manage Azure Functions. (Cloud, Serverless) | Stable, since 4.19 |
| [Azure IoT Hub](azure-iothub-component.md) `camel-azure-iothub` | Send device-to-cloud telemetry messages and device twin reported properties to Azure IoT Hub. (Cloud, IoT, Messaging) | Preview, since 4.24 |
| [Azure Key Vault](azure-key-vault-component.md) `camel-azure-key-vault` | Create, get, update, delete and purge secrets in Azure Key Vault. (Cloud) | Stable, since 3.17 |
| [Azure ServiceBus](azure-servicebus-component.md) `camel-azure-servicebus` | Send and receive messages to/from Azure Service Bus. (Cloud, Messaging) | Stable, since 3.12 |
| [Azure Storage Blob Service](azure-storage-blob-component.md) `camel-azure-storage-blob` | Store, retrieve and manage blobs in Azure Blob Storage. (Cloud, File) | Stable, since 3.3 |
| [Azure Storage Data Lake Service](azure-storage-datalake-component.md) `camel-azure-storage-datalake` | Sends and receives files to/from Azure Data Lake Storage. (Cloud, File, Big Data) | Stable, since 3.8 |
| [Azure Storage Queue Service](azure-storage-queue-component.md) `camel-azure-storage-queue` | Send messages to and receive messages from the queues of Azure Queue Storage. (Cloud, Messaging) | Stable, since 3.3 |
| [Bean Validator](bean-validator-component.md) `camel-bean-validator` | Validate the message body against its Jakarta Bean Validation constraints, failing with a BeanValidationException on a violation. (Validation) | Stable, since 2.3 |
| [Bonita](bonita-component.md) `camel-bonita` | Start cases of processes in a remote Bonita engine through its REST API. (Workflow) | Stable, since 2.19 |
| [Box](box-component.md) `camel-box` | Upload, download and manage the files, folders, comments, collaborations, tasks, groups and users of Box, and receive the events of a Box user. (Cloud, File, API) | Stable, since 2.14 |
| [Braintree](braintree-component.md) `camel-braintree` | Process payments and manage customers, payment methods, subscriptions and disputes with the Braintree payment gateway. (SaaS, Finance) | Stable, since 2.17 |
| [Caffeine Cache](caffeine-cache-component.md) `camel-caffeine` | Store, get and invalidate entries in a local Caffeine cache. (Cache, Clustering) | Stable, since 2.20 |
| [Caffeine LoadCache](caffeine-loadcache-component.md) `camel-caffeine` | Store, get and invalidate entries in a local Caffeine LoadingCache, which loads missing entries with a CacheLoader. (Cache, Clustering) | Stable, since 2.20 |
| [Camunda](camunda-component.md) `camel-camunda` | Start process instances, publish messages, deploy resources and work on jobs of a Camunda 8 cluster. (Workflow, SaaS) | Preview, since 4.19 |
| [Cassandra CQL](cql-component.md) `camel-cassandraql` | Query and update an Apache Cassandra database with CQL statements. (Database, Big Data) | Stable, since 2.15 |
| [Cedar](cedar-component.md) `camel-cedar` | Evaluate embedded Cedar policies to decide whether a principal may perform an action on a resource, and record the allow, deny or error outcome on the exchange. (Security) | Preview, since 4.24 |
| [ChatScript](chatscript-component.md) `camel-chatscript` | Send a message to a bot on a ChatScript server and receive the reply of the bot. (AI, Chat) | Stable, since 3.0 |
| [Chunk](chunk-component.md) `camel-chunk` | Transform a message into text with a Chunk template. (Transformation) | Stable, since 2.15 |
| [Citrus](citrus-component.md) `camel-test-citrus` | Validate the exchanges a route sends against expected messages with Citrus message validation, and reply with simulated responses, in route tests. (Testing) | Preview, since 4.24 |
| [ClickHouse](clickhouse-component.md) `camel-clickhouse` | Insert data into tables of the ClickHouse columnar database and run SQL queries. (Database, Big Data) | Stable, since 4.22 |
| [ClickUp](clickup-component.md) `camel-clickup` | Receive events from a ClickUp Workspace through a webhook. (Cloud) | Preview, since 4.9 |
| [CM SMS Gateway](cm-sms-component.md) `camel-cm-sms` | Send SMS messages via the CM.com SMS Gateway. (Mobile) | Stable, since 2.18 |
| [CoAP](coap-component.md) `camel-coap` | Send and receive messages to/from CoAP (Constrained Application Protocol) capable devices. (IoT) | Stable, since 2.16 |
| [CometD](cometd-component.md) `camel-cometd` | Publish messages to web clients and receive their messages with the CometD/Bayeux protocol, through an embedded Jetty server. (Networking, Messaging) | Stable, since 2.0 |
| [Consul](consul-component.md) `camel-consul` | Read, write and watch keys and events in Consul, and query or register its services, nodes, health checks and sessions. (Cloud, API) | Stable, since 2.18 |
| [Couchbase](couchbase-component.md) `camel-couchbase` | Poll documents from a Couchbase bucket with SQL++ (N1QL) or view queries, and store, get or remove documents by id. (Database) | Stable, since 2.19 |
| [CouchDB](couchdb-component.md) `camel-couchdb` | Receive the changes of a CouchDB database from its \_changes feed, and save, get and delete documents in a CouchDB database. (Database) | Stable, since 2.11 |
| [Cron](cron-component.md) `camel-cron` | Trigger events at the times of a cron expression, using a cron implementation such as camel-quartz or camel-spring. (Scheduling) | Stable, since 3.1 |
| [Crypto (JCE)](crypto-component.md) `camel-crypto` | Sign message bodies and verify their signatures with java.security.Signature of the Java Cryptography Architecture. (Security, Transformation) | Stable, since 2.3 |
| [CXF](cxf-component.md) `camel-cxf-soap` | Expose SOAP services, or invoke operations of SOAP services, using Apache CXF. (HTTP, Web Service) | Stable, since 1.0 |
| [CXF-RS](cxfrs-component.md) `camel-cxf-rest` | Expose REST services described by JAX-RS resource classes, or send requests to REST services, using Apache CXF. (REST) | Stable, since 2.0 |
| [CyberArk Vault](cyberark-vault-component.md) `camel-cyberark-vault` | Retrieve and store secrets in CyberArk Conjur. (Cloud, Security) | Stable, since 4.17 |
| [Dapr](dapr-component.md) `camel-dapr` | Invoke services, manage state, publish and subscribe to events, and use the bindings, secrets, configuration, locks and workflows of the Dapr building blocks through the Dapr sidecar. (Cloud, SaaS) | Stable, since 4.12 |
| [Debezium DB2 Connector](debezium-db2-component.md) `camel-debezium-db2` | Capture the row changes of tables in an IBM Db2 database with the Debezium Db2 connector. (Database) | Stable, since 3.17 |
| [Debezium MongoDB Connector](debezium-mongodb-component.md) `camel-debezium-mongodb` | Capture the document changes of collections in a MongoDB replica set or sharded cluster with the Debezium MongoDB connector. (Database) | Stable, since 3.0 |
| [Debezium MySQL Connector](debezium-mysql-component.md) `camel-debezium-mysql` | Capture the row changes of tables in a MySQL database with the Debezium MySQL connector. (Database) | Stable, since 3.0 |
| [Debezium Oracle Connector](debezium-oracle-component.md) `camel-debezium-oracle` | Capture the row changes of tables in an Oracle database with the Debezium Oracle connector. (Database) | Stable, since 3.17 |
| [Debezium PostgreSQL Connector](debezium-postgres-component.md) `camel-debezium-postgres` | Capture the row changes of tables in a PostgreSQL database with the Debezium PostgreSQL connector. (Database) | Stable, since 3.0 |
| [Debezium SQL Server Connector](debezium-sqlserver-component.md) `camel-debezium-sqlserver` | Capture the row changes of tables in a SQL Server database with the Debezium SQL Server connector. (Database) | Stable, since 3.0 |
| [Deep Java Library](djl-component.md) `camel-djl` | Run inference with a deep learning model on the message body using Deep Java Library (DJL). (AI) | Stable, since 3.3 |
| [DFDL](dfdl-component.md) `camel-dfdl` | Transform fixed format data, such as EDI messages, to and from XML with a DFDL (Data Format Description Language) schema, using Apache Daffodil. (Transformation) | Stable, since 4.11 |
| [DHIS2](dhis2-component.md) `camel-dhis2` | Get, create, update and delete DHIS2 resources and generate the DHIS2 analytics tables through the DHIS2 Web API. (API) | Stable, since 4.0 |
| [Disruptor](disruptor-component.md) `camel-disruptor` | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). (Messaging) | Stable, since 2.12 |
| [Disruptor VM](disruptor-vm-component.md) `camel-disruptor` | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). (Messaging) | Stable, since 2.12 |
| [DNS](dns-component.md) `camel-dns` | Query DNS records and resolve host names to IP addresses, using the dnsjava library. (Networking) | Stable, since 2.7 |
| [Docker](docker-component.md) `camel-docker` | Manage Docker containers, images and networks, and receive Docker events and container statistics. (Cloud, Container) | Stable, since 2.15 |
| [Docling](docling-component.md) `camel-docling` | Convert documents such as PDF, Word or HTML files to Markdown, HTML, JSON or text, extract their metadata or chunk them, with the docling CLI or a docling-serve server. (Transformation, AI) | Stable, since 4.15 |
| [Drill](drill-component.md) `camel-drill` | Perform queries against an Apache Drill cluster. (Database, Big Data) | Stable, since 2.19 |
| [Dropbox](dropbox-component.md) `camel-dropbox` | Upload, download, move, delete and search files and folders on Dropbox. (Cloud, File, API) | Stable, since 2.14 |
| [DuckDB](duckdb-component.md) `camel-duckdb` | Execute SQL statements and queries, insert rows and bulk load files into DuckDB, the in-process analytical SQL database. (Database, Big Data) | Stable, since 4.22 |
| [Dynamic Router Control](dynamic-router-control-component.md) `camel-dynamic-router` | Add, update and remove the subscriptions of the channels of the Dynamic Router, and list them with their routing statistics. (Messaging) | Stable, since 4.4 |
| [Ehcache](ehcache-component.md) `camel-ehcache` | Store, get and remove the entries of an Ehcache 3 cache, and receive the events of its entries. (Cache, Clustering) | Stable, since 2.18 |
| [Elasticsearch](elasticsearch-component.md) `camel-elasticsearch` | Index, update, get, search and delete documents and indices in Elasticsearch with the Java API Client. (Search, Monitoring) | Stable, since 3.19 |
| [Elasticsearch Low level Rest Client](elasticsearch-rest-client-component.md) `camel-elasticsearch-rest-client` | Index, get, delete and search documents, and create and delete indices, in Elasticsearch or OpenSearch with the Elasticsearch low-level REST client. (Search) | Stable, since 4.3 |
| [FHIR](fhir-component.md) `camel-fhir` | Create, read, update, delete and search healthcare resources on a FHIR (Fast Healthcare Interoperability Resources) server with the HAPI FHIR client. (API) | Stable, since 2.23 |
| [File Watch](file-watch-component.md) `camel-file-watch` | Receive an event when a file or directory is created, modified or deleted in a directory of the file system. (File) | Stable, since 3.0 |
| [Flatpack](flatpack-component.md) `camel-flatpack` | Parse fixed-length and delimited files with the FlatPack library, and send the rows to the consumers of the same endpoint. (Transformation) | Stable, since 1.4 |
| [Flink](flink-component.md) `camel-flink` | Run Apache Flink DataStream jobs, passing the message body to a callback that builds the job. (Transformation, Big Data) | Stable, since 2.18 |
| [Flowable](flowable-component.md) `camel-flowable` | Send events to and receive events from Flowable BPMN processes and CMMN cases through the channels of the Flowable Event Registry. (Workflow) | Stable, since 4.9 |
| [FOP](fop-component.md) `camel-fop` | Render XSL-FO documents into PDF, PostScript, PNG and other output formats with Apache FOP. (File, Transformation) | Stable, since 2.10 |
| [Freemarker](freemarker-component.md) `camel-freemarker` | Render a FreeMarker template with the data of the message and use the text it writes as the new message body. (Transformation) | Stable, since 2.10 |
| [FTP](ftp-component.md) `camel-ftp` | Upload files to and download files from FTP servers. (File) | Stable, since 1.1 |
| [FTPS](ftps-component.md) `camel-ftp` | Upload files to and download files from FTP servers over TLS (FTPS). (File) | Stable, since 2.2 |
| [Geocoder](geocoder-component.md) `camel-geocoder` | Look up the latitude and longitude of an address, or the address of a latitude and longitude, with Google or a Nominatim server. (API, Search) | Stable, since 2.12 |
| [Git](git-component.md) `camel-git` | Run git operations, such as clone, commit, push and pull, on a local repository with JGit, and receive its commits, branches and tags. (File) | Stable, since 2.16 |
| [GitHub2](github2-component.md) `camel-github2` | Poll a GitHub repository for new commits, pull requests, comments, tags and events, and comment on and close pull requests, set commit statuses, read files and create issues. (File, Cloud, API) | Stable, since 4.18 |
| [Google BigQuery](google-bigquery-component.md) `camel-google-bigquery` | Insert rows into Google BigQuery tables. (Cloud, Big Data) | Stable, since 2.20 |
| [Google BigQuery Standard SQL](google-bigquery-sql-component.md) `camel-google-bigquery` | Run SQL queries and statements in Google BigQuery. (Cloud, Messaging) | Stable, since 2.23 |
| [Google Calendar](google-calendar-component.md) `camel-google-calendar` | Manage calendars, events and access control rules in Google Calendar through the Google Calendar API. (API, Cloud) | Stable, since 2.15 |
| [Google Calendar Stream](google-calendar-stream-component.md) `camel-google-calendar` | Receive the events of a Google Calendar by polling the Google Calendar API. (Cloud) | Stable, since 2.23 |
| [Google Cloud Functions](google-functions-component.md) `camel-google-functions` | Manage and call functions in Google Cloud Functions. (Cloud) | Stable, since 3.9 |
| [Google Cloud Speech To Text](google-speech-to-text-component.md) `camel-google-speech-to-text` | Transcribe audio to text with the Google Cloud Speech-to-Text API. (Cloud, AI) | Stable, since 4.19 |
| [Google Cloud Text To Speech](google-text-to-speech-component.md) `camel-google-text-to-speech` | Synthesize speech audio from text and list the available voices with Google Cloud Text-to-Speech. (Cloud, AI) | Stable, since 4.19 |
| [Google Cloud Vision](google-vision-component.md) `camel-google-vision` | Detect labels, text, faces, logos, objects and more in images with the Google Cloud Vision API. (Cloud, AI) | Stable, since 4.19 |
| [Google Drive](google-drive-component.md) `camel-google-drive` | Manage files in Google Drive. (File, Cloud, API) | Stable, since 2.14 |
| [Google Firestore](google-firestore-component.md) `camel-google-firestore` | Store, retrieve and query documents in Google Cloud Firestore collections. (Cloud, Database) | Stable, since 4.19 |
| [Google Mail](google-mail-component.md) `camel-google-mail` | Send, read and manage the messages, drafts, threads and labels of a Google Mail (Gmail) mailbox with the Gmail API. (Cloud, API, Mail) | Stable, since 2.15 |
| [Google Mail Stream](google-mail-stream-component.md) `camel-google-mail` | Receive the mails of a Google Mail (Gmail) mailbox that match a search query, by polling the Gmail API. (Cloud, Mail) | Stable, since 2.22 |
| [Google Pubsub](google-pubsub-component.md) `camel-google-pubsub` | Send messages to Google Cloud Pub/Sub topics and receive messages from Pub/Sub subscriptions. (Cloud, Messaging) | Stable, since 2.19 |
| [Google Secret Manager](google-secret-manager-component.md) `camel-google-secret-manager` | Create, access, list and delete secrets in Google Cloud Secret Manager. (Cloud) | Stable, since 3.16 |
| [Google Sheets](google-sheets-component.md) `camel-google-sheets` | Manage spreadsheets in Google Sheets. (Cloud, Document) | Stable, since 2.23 |
| [Google Sheets Stream](google-sheets-stream-component.md) `camel-google-sheets` | Receive the values of ranges of a Google Sheets spreadsheet, or the whole spreadsheet, on every poll. (Cloud, Document) | Stable, since 2.23 |
| [Google Storage](google-storage-component.md) `camel-google-storage` | Store and retrieve objects from Google Cloud Storage Service using the google-cloud-storage library. (Cloud) | Stable, since 3.9 |
| [Google Vertex AI](google-vertexai-component.md) `camel-google-vertexai` | Generate text, images and embeddings with Gemini, Imagen and partner models, such as Claude, on Google Cloud Vertex AI. (AI, Cloud) | Stable, since 4.17 |
| [GraphQL](graphql-component.md) `camel-graphql` | Send GraphQL queries and mutations and receive subscription events. (API) | Stable, since 3.0 |
| [gRPC](grpc-component.md) `camel-grpc` | Expose gRPC services and call remote gRPC services, with Protocol Buffers messages over HTTP/2. (RPC) | Stable, since 2.19 |
| [HashiCorp Vault](hashicorp-vault-component.md) `camel-hashicorp-vault` | Create, read, delete and list secrets in a KV version 2 secrets engine of HashiCorp Vault. (Cloud, Cloud) | Stable, since 3.18 |
| [Hazelcast Instance](hazelcast-instance-component.md) `camel-hazelcast` | Receive an event when a member joins or leaves a Hazelcast cluster. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast List](hazelcast-list-component.md) `camel-hazelcast` | Add, get and remove the items of a Hazelcast distributed list, and receive an event when an item is added or removed. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast Map](hazelcast-map-component.md) `camel-hazelcast` | Put, get, query and remove the entries of a Hazelcast distributed map, and receive an event when an entry changes. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast Multimap](hazelcast-multimap-component.md) `camel-hazelcast` | Put, get and remove the values of the keys of a Hazelcast distributed multimap, and receive an event when an entry changes. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast PN Counter](hazelcast-pncounter-component.md) `camel-hazelcast` | Increment, decrement and read a Hazelcast PN counter, a CRDT counter. (Cache, Clustering) | Stable, since 4.19 |
| [Hazelcast Queue](hazelcast-queue-component.md) `camel-hazelcast` | Add, poll and remove the items of a Hazelcast distributed queue, and receive its items or an event when an item is added or removed. (Cache, Clustering, Messaging) | Stable, since 2.7 |
| [Hazelcast Replicated Map](hazelcast-replicatedmap-component.md) `camel-hazelcast` | Put, get and remove the entries of a Hazelcast replicated map, and receive an event when an entry changes. (Cache, Clustering) | Stable, since 2.16 |
| [Hazelcast Ringbuffer](hazelcast-ringbuffer-component.md) `camel-hazelcast` | Add items to a Hazelcast ringbuffer, and read the item at its head or its tail. (Cache, Clustering) | Stable, since 2.16 |
| [Hazelcast SEDA](hazelcast-seda-component.md) `camel-hazelcast` | Send and receive messages asynchronously between Camel routes, in the same or in different JVMs, through a Hazelcast queue. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast Set](hazelcast-set-component.md) `camel-hazelcast` | Add and remove the items of a Hazelcast distributed set, and receive an event when an item is added or removed. (Cache, Clustering) | Stable, since 2.7 |
| [Hazelcast Topic](hazelcast-topic-component.md) `camel-hazelcast` | Publish messages to a Hazelcast topic, and receive the messages published to it. (Cache, Clustering) | Stable, since 2.15 |
| [Hibernate](hibernate-component.md) `camel-hibernate` | Run HQL queries, look up, insert and upsert entities, and poll entities from a relational database with Hibernate ORM. (Database) | Preview, since 4.24 |
| [HiveMQ](hivemq-component.md) `camel-hivemq` | Send messages to and receive messages from an MQTT broker with the HiveMQ MQTT Client. (Messaging, IoT) | Preview, since 4.23 |
| [HTTP](http-component.md) `camel-http` | Send requests to external HTTP servers using Apache HTTP Client 5.x. (HTTP) | Stable, since 2.3 |
| [Huawei Cloud Face Recognition Service (FRS)](hwcloud-frs-component.md) `camel-huaweicloud-frs` | Detect faces in images, compare the faces in two images and check the liveness of a person in a video with Huawei Cloud Face Recognition Service (FRS). (Cloud, Messaging) | Stable, since 3.15 |
| [Huawei Cloud Image Recognition](hwcloud-imagerecognition-component.md) `camel-huaweicloud-imagerecognition` | Recognize celebrities and tag the objects, scenes and concepts in images with Huawei Cloud Image Recognition. (Cloud, AI) | Stable, since 3.12 |
| [Huawei Distributed Message Service (DMS)](hwcloud-dms-component.md) `camel-huaweicloud-dms` | Create, update, query, list and delete Kafka and RabbitMQ instances of Huawei Cloud Distributed Message Service (DMS). (Cloud) | Stable, since 3.12 |
| [Huawei FunctionGraph](hwcloud-functiongraph-component.md) `camel-huaweicloud-functiongraph` | Invoke serverless functions in Huawei Cloud FunctionGraph. (Cloud, Serverless) | Stable, since 3.11 |
| [Huawei Identity and Access Management (IAM)](hwcloud-iam-component.md) `camel-huaweicloud-iam` | List, read and update the users and user groups of Huawei Cloud Identity and Access Management (IAM). (Cloud) | Stable, since 3.11 |
| [Huawei Object Storage Service (OBS)](hwcloud-obs-component.md) `camel-huaweicloud-obs` | Upload, download and list objects and manage buckets of Huawei Cloud Object Storage Service (OBS). (Cloud) | Stable, since 3.12 |
| [Huawei Simple Message Notification (SMN)](hwcloud-smn-component.md) `camel-huaweicloud-smn` | Publish messages to topics of Huawei Cloud Simple Message Notification (SMN). (Cloud, Messaging) | Stable, since 3.8 |
| [Hugging Face](huggingface-component.md) `camel-huggingface` | Run Hugging Face models for tasks such as text classification, summarization, chat and speech recognition, in a Python process of Deep Java Library (DJL). (AI) | Stable, since 4.19 |
| [IBM Cloud Object Storage](ibm-cos-component.md) `camel-ibm-cos` | Store and retrieve objects from IBM Cloud Object Storage. (Cloud, File) | Stable, since 4.16 |
| [IBM Secrets Manager](ibm-secrets-manager-component.md) `camel-ibm-secrets-manager` | Create, get, update, list and delete secrets in IBM Cloud Secrets Manager. (Cloud, Cloud) | Stable, since 4.11 |
| [IBM Watson Discovery](ibm-watson-discovery-component.md) `camel-ibm-watson-discovery` | Search an IBM Watson Discovery project with natural language queries and manage its collections and documents. (AI, Cloud) | Stable, since 4.16 |
| [IBM Watson Language](ibm-watson-language-component.md) `camel-ibm-watson-language` | Analyze text and web pages with IBM Watson Natural Language Understanding. (AI, Cloud) | Stable, deprecated, since 4.16 |
| [IBM Watson Speech to Text](ibm-watson-speech-to-text-component.md) `camel-ibm-watson-speech-to-text` | Transcribe audio to text with IBM Watson Speech to Text, and list or get its speech models and custom language models. (AI, Cloud) | Stable, since 4.17 |
| [IBM Watson Text to Speech](ibm-watson-text-to-speech-component.md) `camel-ibm-watson-text-to-speech` | Synthesize speech from text with IBM Watson Text to Speech, and list or get its voices, custom models and the pronunciation of words. (AI, Cloud) | Stable, since 4.17 |
| [IBM watsonx.ai](ibm-watsonx-ai-component.md) `camel-ibm-watsonx-ai` | Generate text, chat, embed, rerank and tokenize text, extract and classify documents, detect harmful content and forecast time series with the foundation models and deployments of IBM watsonx.ai. (AI, Cloud) | Stable, since 4.18 |
| [IBM watsonx.data](ibm-watsonx-data-component.md) `camel-ibm-watsonx-data` | Manage the catalogs, schemas, tables, engines and storage registrations of an IBM watsonx.data lakehouse. (Cloud, Database) | Stable, since 4.19 |
| [Iggy](iggy-component.md) `camel-iggy` | Send messages to and receive messages from topics of the Apache Iggy message streaming platform. (Messaging) | Preview, since 4.17 |
| [Ignite Cache](ignite-cache-component.md) `camel-ignite` | Perform cache operations on an Ignite cache or consume changes from a continuous query. (Cache, Clustering) | Stable, since 2.17 |
| [Ignite Compute](ignite-compute-component.md) `camel-ignite` | Run compute operations on an Ignite cluster. (Cache, Clustering) | Stable, since 2.17 |
| [Ignite Events](ignite-events-component.md) `camel-ignite` | Receive the events that the local Ignite node records, such as cache, task and discovery events. (Messaging, Cache, Clustering) | Stable, since 2.17 |
| [Ignite ID Generator](ignite-idgen-component.md) `camel-ignite` | Generate unique IDs from an Ignite atomic sequence that the nodes of the cluster share. (Cache, Clustering) | Stable, since 2.17 |
| [Ignite Messaging](ignite-messaging-component.md) `camel-ignite` | Send and receive messages from an Ignite topic. (Messaging) | Stable, since 2.17 |
| [Ignite Queues](ignite-queue-component.md) `camel-ignite` | Add, take and inspect the elements of a distributed Ignite queue. (Cache, Clustering, Messaging) | Stable, since 2.17 |
| [Ignite Sets](ignite-set-component.md) `camel-ignite` | Add, remove and inspect the elements of a distributed Ignite set. (Cache, Clustering) | Stable, since 2.17 |
| [Infinispan](infinispan-component.md) `camel-infinispan` | Read and write the entries of caches on a remote Infinispan server with the Hot Rod client, and receive their events. (Cache, Clustering) | Stable, since 2.13 |
| [Infinispan Embedded](infinispan-embedded-component.md) `camel-infinispan-embedded` | Read and write the entries of caches of an Infinispan cache manager embedded in the application, and receive their events. (Cache, Clustering) | Stable, since 2.13 |
| [InfluxDB](influxdb-component.md) `camel-influxdb` | Write points to and run queries on InfluxDB v1, a time series database. (Database) | Stable, since 2.18 |
| [InfluxDB2](influxdb2-component.md) `camel-influxdb2` | Write time series data to InfluxDB 2.x. (Database) | Stable, since 3.20 |
| [JCache](jcache-component.md) `camel-jcache` | Put, get and remove the entries of a JSR-107 (JCache) cache, and receive its cache entry events. (Cache, Clustering) | Stable, since 2.17 |
| [JCR](jcr-component.md) `camel-jcr` | Store and read nodes in a JCR (Java Content Repository) and receive its observation events. (Database, CMS) | Stable, since 1.3 |
| [JDBC](jdbc-component.md) `camel-jdbc` | Execute the SQL statement of the message body on a database through a JDBC DataSource. (Database) | Stable, since 1.2 |
| [Jetty](jetty-component.md) `camel-jetty` | Expose HTTP endpoints using Jetty 12. (HTTP) | Stable, since 1.2 |
| [JGroups](jgroups-component.md) `camel-jgroups` | Exchange messages with JGroups clusters. (Clustering, Messaging) | Stable, since 2.13 |
| [JGroups raft](jgroups-raft-component.md) `camel-jgroups-raft` | Append data to the replicated log of a JGroups-raft cluster, and receive the leader and follower role changes of the local member. (Clustering, Messaging) | Stable, since 2.24 |
| [Jira](jira-component.md) `camel-jira` | Create, update and query issues in Atlassian Jira, and poll Jira for new issues, new comments and changed fields. (Document) | Stable, since 3.0 |
| [JMS](jms-component.md) `camel-jms` | Send and receive messages to/from JMS message brokers. (Messaging) | Stable, since 1.0 |
| [JMX](jmx-component.md) `camel-jmx` | Receive the notifications of an MBean on a local or remote MBean server, or of a JMX monitor that observes an MBean attribute. (Monitoring) | Stable, since 2.6 |
| [JOLT](jolt-component.md) `camel-jolt` | Transform JSON to JSON with a JOLT specification. (Transformation) | Stable, since 2.16 |
| [JOOQ](jooq-component.md) `camel-jooq` | Store and consume jOOQ records in an SQL database, and run jOOQ or plain SQL queries. (Database) | Stable, since 3.0 |
| [JPA](jpa-component.md) `camel-jpa` | Store and retrieve Java objects from databases using Java Persistence API (JPA). (Database) | Stable, since 1.0 |
| [JSLT](jslt-component.md) `camel-jslt` | Query or transform JSON payloads using JSLT. (Transformation) | Stable, since 3.1 |
| [JSON Schema Validator](json-validator-component.md) `camel-json-validator` | Validate the JSON in the message body or in a header against a JSON Schema, with the NetworkNT JSON Schema Validator. (Validation) | Stable, since 2.20 |
| [JSONata](jsonata-component.md) `camel-jsonata` | Transform JSON data with a JSONata expression. (Transformation) | Stable, since 3.5 |
| [JT400](jt400-component.md) `camel-jt400` | Send and receive data queue entries and message queue messages, and call programs and service programs, on an IBM i system (formerly AS/400 and iSeries). (Messaging) | Stable, since 1.5 |
| [JTE](jte-component.md) `camel-jte` | Transform messages using a Java based template engine (JTE). (Transformation) | Stable, since 4.4 |
| [Kafka](kafka-component.md) `camel-kafka` | Send and receive messages to/from an Apache Kafka broker. (Messaging) | Stable, since 2.13 |
| [Kafka Share](kafka-share-component.md) `camel-kafka-share` | Consume messages from Apache Kafka topics as a queue, using a share group. (Messaging) | Preview, since 4.23 |
| [Keycloak](keycloak-component.md) `camel-keycloak` | Manage the realms, users, roles, groups, clients and other resources of Keycloak with its Admin API, and receive Keycloak user and admin events. (Security, Management) | Stable, since 4.15 |
| [Knative](knative-component.md) `camel-knative` | Send events to and receive events from Knative brokers, channels and services as CloudEvents over HTTP. (Cloud) | Stable, since 3.15 |
| [Knative Http](knative-http-component.md) `camel-knative-http` | Camel Knative HTTP (Cloud, HTTP) | Stable, since 3.15 |
| [KServe](kserve-component.md) `camel-kserve` | Send inference requests to an AI model server over the KServe Open Inference Protocol v2 gRPC API, and check the readiness, liveness and metadata of the server and its models. (AI) | Stable, since 4.10 |
| [Kubernetes ConfigMap](kubernetes-config-maps-component.md) `camel-kubernetes` | Perform operations on Kubernetes ConfigMaps and get notified on ConfigMap changes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Cronjob](kubernetes-cronjob-component.md) `camel-kubernetes` | Perform operations on Kubernetes CronJobs. (Container, Cloud) | Stable, since 4.3 |
| [Kubernetes Custom Resources](kubernetes-custom-resources-component.md) `camel-kubernetes` | Perform operations on Kubernetes Custom Resources and get notified on Custom Resource changes. (Container, Cloud) | Stable, since 3.7 |
| [Kubernetes Deployments](kubernetes-deployments-component.md) `camel-kubernetes` | Perform operations on Kubernetes Deployments and get notified on Deployment changes. (Container, Cloud) | Stable, since 2.20 |
| [Kubernetes Event](kubernetes-events-component.md) `camel-kubernetes` | Perform operations on Kubernetes Events and get notified on Event changes. (Container, Cloud) | Stable, since 3.20 |
| [Kubernetes HPA](kubernetes-hpa-component.md) `camel-kubernetes` | Perform operations on Kubernetes Horizontal Pod Autoscalers (HPA) and get notified on HPA changes. (Container, Cloud) | Stable, since 2.23 |
| [Kubernetes Job](kubernetes-job-component.md) `camel-kubernetes` | Perform operations on Kubernetes Jobs. (Container, Cloud) | Stable, since 2.23 |
| [Kubernetes Namespaces](kubernetes-namespaces-component.md) `camel-kubernetes` | Perform operations on Kubernetes Namespaces and get notified on Namespace changes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Nodes](kubernetes-nodes-component.md) `camel-kubernetes` | Perform operations on Kubernetes Nodes and get notified on Node changes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Persistent Volume](kubernetes-persistent-volumes-component.md) `camel-kubernetes` | Perform operations on Kubernetes Persistent Volumes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Persistent Volume Claim](kubernetes-persistent-volumes-claims-component.md) `camel-kubernetes` | Perform operations on Kubernetes Persistent Volume Claims. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Pods](kubernetes-pods-component.md) `camel-kubernetes` | Perform operations on Kubernetes Pods and get notified on Pod changes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Replication Controller](kubernetes-replication-controllers-component.md) `camel-kubernetes` | Perform operations on Kubernetes Replication Controllers and get notified on Replication Controller changes. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Resources Quota](kubernetes-resources-quota-component.md) `camel-kubernetes` | Perform operations on Kubernetes Resource Quotas. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Secrets](kubernetes-secrets-component.md) `camel-kubernetes` | Perform operations on Kubernetes Secrets. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Service Account](kubernetes-service-accounts-component.md) `camel-kubernetes` | Perform operations on Kubernetes Service Accounts. (Container, Cloud) | Stable, since 2.17 |
| [Kubernetes Services](kubernetes-services-component.md) `camel-kubernetes` | Perform operations on Kubernetes Services and get notified on Service changes. (Container, Cloud) | Stable, since 2.17 |
| [Kudu](kudu-component.md) `camel-kudu` | Insert, update, upsert, delete and scan rows of Apache Kudu tables, and create tables. (Database, IoT, Cloud) | Stable, since 3.0 |
| [LangChain4j Agent](langchain4j-agent-component.md) `camel-langchain4j-agent` | Send a message to an AI agent of LangChain4j, which can call Camel routes and MCP servers as tools, and return its answer. (AI) | Preview, since 4.14 |
| [LangChain4j Chat](langchain4j-chat-component.md) `camel-langchain4j-chat` | Send a message, a prompt template filled with variables, or a conversation to a chat model of LangChain4j and return its answer as text. (AI) | Stable, since 4.5 |
| [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) `camel-langchain4j-embeddingstore` | Add, remove and search embeddings in a LangChain4j embedding store (a vector database). (Database, AI) | Stable, since 4.14 |
| [LangChain4j Embeddings](langchain4j-embeddings-component.md) `camel-langchain4j-embeddings` | Compute the embedding of a text, or of a List of texts, with an embedding model of LangChain4j, to store in a vector database or to search one by similarity. (AI) | Stable, since 4.5 |
| [LangChain4j Ingest](langchain4j-ingest-component.md) `camel-langchain4j-ingest` | Ingest documents into a LangChain4j EmbeddingStore: the message body is split into text segments, or taken whole as media, embedded with an EmbeddingModel and stored. (AI) | Preview, since 4.23 |
| [LangChain4j Web Search](langchain4j-web-search-component.md) `camel-langchain4j-web-search` | Search the web with a LangChain4j web search engine, such as Tavily or Google Custom Search. (AI) | Stable, since 4.8 |
| [LDAP](ldap-component.md) `camel-ldap` | Perform searches on LDAP servers. (Database, Security) | Stable, since 1.5 |
| [LDIF](ldif-component.md) `camel-ldif` | Apply the changes of an LDIF message body to an LDAP server. (Database, Security) | Stable, since 2.20 |
| [Lucene](lucene-component.md) `camel-lucene` | Index messages into an Apache Lucene index and search the index with Lucene queries. (Database, Search) | Stable, since 2.2 |
| [Lumberjack](lumberjack-component.md) `camel-lumberjack` | Receive log events from Elastic Beats, such as Filebeat, and other clients of the Lumberjack protocol. (Monitoring) | Stable, since 2.18 |
| [Mail](mail-component.md) `camel-mail` | Send emails with SMTP and receive emails by polling a mailbox with IMAP or POP3. (Mail) | Stable, since 1.0 |
| [MapStruct](mapstruct-component.md) `camel-mapstruct` | Convert the message body to another Java type with the MapStruct mappers found on the classpath. (Transformation) | Stable, since 3.19 |
| [Master](master-component.md) `camel-master` | Consume from an endpoint on only one node of a cluster at a time, with automatic failover to another node when that node loses the leadership. (Clustering) | Stable, since 2.20 |
| [Metrics](metrics-component.md) `camel-metrics` | Update counters, gauges, histograms, meters and timers of a Dropwizard Metrics registry from Camel routes. (Monitoring) | Stable, since 2.14 |
| [Micrometer](micrometer-component.md) `camel-micrometer` | Collect various metrics directly from Camel routes using the Micrometer library. (Monitoring) | Stable, since 2.22 |
| [Microsoft Teams](microsoft-teams-component.md) `camel-microsoft-teams` | Receive the new messages of a Microsoft Teams channel and post messages to it. (Chat) | Preview, since 4.25 |
| [Milvus](milvus-component.md) `camel-milvus` | Create collections and indexes, and insert, upsert, delete, search and query entities in the Milvus vector database. (Database, AI) | Stable, since 4.5 |
| [Mina](mina-component.md) `camel-mina` | Send and receive data over TCP or UDP sockets, or over a pipe within the same JVM, with Apache MINA 2.x. (Networking) | Stable, since 2.10 |
| [MINA SFTP](mina-sftp-component.md) `camel-mina-sftp` | Upload and download files to/from SFTP servers using Apache MINA SSHD. (File) | Stable, since 4.18 |
| [Minio](minio-component.md) `camel-minio` | Store and retrieve objects in MinIO or another Amazon S3 compatible object storage. (Cloud, File) | Stable, deprecated, since 3.5 |
| [MLLP](mllp-component.md) `camel-mllp` | Send and receive HL7 messages over TCP with the MLLP (Minimal Lower Layer Protocol) framing. (Health) | Stable, since 2.17 |
| [MongoDB](mongodb-component.md) `camel-mongodb` | Insert, query, update and delete documents in MongoDB collections, and receive new documents or change events from a collection. (Database) | Stable, since 2.19 |
| [MongoDB GridFS](mongodb-gridfs-component.md) `camel-mongodb-gridfs` | Store, read and remove files in a MongoDB GridFS bucket, and receive the files that are uploaded to it. (Database, File) | Stable, since 2.18 |
| [MTConnect](mtconnect-component.md) `camel-mtconnect` | Receive the observations of an MTConnect agent through its streaming sample request or by polling it, one message per observation, or send the probe, current, sample and asset requests on demand. (IoT) | Preview, since 4.24 |
| [Mustache](mustache-component.md) `camel-mustache` | Render a Mustache template with the data of the message and use the text it writes as the new message body. (Transformation) | Stable, since 2.12 |
| [MVEL](mvel-component.md) `camel-mvel` | Transform messages using an MVEL template. (Transformation, Script) | Stable, since 2.12 |
| [MyBatis](mybatis-component.md) `camel-mybatis` | Query, insert, update or delete rows in a relational database, or poll it for rows, with MyBatis mapped statements. (Database) | Stable, since 2.7 |
| [MyBatis Bean](mybatis-bean-component.md) `camel-mybatis` | Call a method of a MyBatis mapper interface to query, insert, update or delete rows in a relational database. (Database) | Stable, since 2.22 |
| [Nats](nats-component.md) `camel-nats` | Send and receive messages with the NATS messaging system, including JetStream streams. (Messaging) | Stable, since 2.17 |
| [Neo4j](neo4j-component.md) `camel-neo4j` | Create, find and delete nodes in a Neo4j graph database, run Cypher queries, and store and search vector embeddings in a Neo4j vector index. (Database, AI) | Stable, since 4.10 |
| [Netty](netty-component.md) `camel-netty` | Send and receive data over TCP or UDP sockets with Netty 4.x. (Networking) | Stable, since 2.14 |
| [Netty HTTP](netty-http-component.md) `camel-netty-http` | Expose HTTP endpoints and send requests to HTTP servers, using Netty. (Networking, HTTP) | Stable, since 2.14 |
| [OAI-PMH](oaipmh-component.md) `camel-oaipmh` | Harvest records and metadata from a repository with the OAI-PMH protocol. (Search) | Stable, since 3.5 |
| [OData](odata-component.md) `camel-odata` | Read, create, update and delete the entities of an OData V4 service over HTTP, using JSON. (HTTP) | Preview, since 4.23 |
| [Olingo2](olingo2-component.md) `camel-olingo2` | Read and change the resources of an OData 2.0 service with Apache Olingo. (Cloud) | Stable, deprecated, since 2.14 |
| [Olingo4](olingo4-component.md) `camel-olingo4` | Read, create, update and delete the resources of OData 4.0 services using the Apache Olingo client. (Cloud) | Stable, deprecated, since 2.19 |
| [OPA](opa-component.md) `camel-opa` | Evaluate an Open Policy Agent (OPA) policy decision for each message and set the allow or deny verdict in headers. (Security) | Preview, since 4.23 |
| [OPC UA Browser](milo-browse-component.md) `camel-milo` | Browse the nodes of an OPC UA server and the references between them. (IoT) | Stable, since 3.15 |
| [OPC UA Client](milo-client-component.md) `camel-milo` | Read, write and monitor the values of nodes, and call methods, on an OPC UA server. (IoT) | Stable, since 2.19 |
| [OPC UA Server](milo-server-component.md) `camel-milo` | Expose values as variable nodes of an embedded OPC UA server, which OPC UA clients can read and write. (IoT) | Stable, since 2.19 |
| [OpenAI](openai-component.md) `camel-openai` | Send chat, Responses API, embeddings, audio, image, moderation and batch requests to OpenAI or an OpenAI-compatible server with the OpenAI Java SDK, and receive OpenAI webhook events. (AI) | Stable, since 4.17 |
| [OpenFeature](openfeature-component.md) `camel-openfeature` | Evaluate feature flags through the OpenFeature API, with flagd or any other OpenFeature provider. (Cloud) | Preview, since 4.23 |
| [OpenFGA](openfga-component.md) `camel-openfga` | Check authorization against an OpenFGA store, list and read its relationships, and write or delete relationship tuples. (Security) | Preview, since 4.23 |
| [OpenSearch](opensearch-component.md) `camel-opensearch` | Index, update, get, search and delete documents and indices in OpenSearch with the OpenSearch Java client. (Search, Monitoring) | Stable, since 4.0 |
| [OpenShift Build Config](openshift-build-configs-component.md) `camel-kubernetes` | Perform operations on OpenShift Build Configs. (Container, Cloud) | Stable, since 2.17 |
| [OpenShift Builds](openshift-builds-component.md) `camel-kubernetes` | Perform operations on OpenShift Builds. (Container, Cloud) | Stable, since 2.17 |
| [OpenShift Deployment Configs](openshift-deploymentconfigs-component.md) `camel-kubernetes` | Perform operations on OpenShift Deployment Configs and get notified on Deployment Config changes. (Container, Cloud) | Stable, since 3.18 |
| [OpenStack Cinder](openstack-cinder-component.md) `camel-openstack` | Manage volumes and volume snapshots in OpenStack Cinder block storage. (Container) | Stable, deprecated, since 2.19 |
| [OpenStack Glance](openstack-glance-component.md) `camel-openstack` | Manage virtual machine images in OpenStack Glance. (Container) | Stable, deprecated, since 2.19 |
| [OpenStack Keystone](openstack-keystone-component.md) `camel-openstack` | Manage regions, domains, projects, users and groups in the OpenStack Keystone identity service. (Container) | Stable, deprecated, since 2.19 |
| [OpenStack Neutron](openstack-neutron-component.md) `camel-openstack` | Manage networks, subnets, ports and routers in OpenStack Neutron. (Container) | Stable, deprecated, since 2.19 |
| [OpenStack Nova](openstack-nova-component.md) `camel-openstack` | Manage servers, flavors and key pairs in OpenStack Nova compute. (Container) | Stable, deprecated, since 2.19 |
| [OpenStack Swift](openstack-swift-component.md) `camel-openstack` | Store and retrieve objects and manage containers in OpenStack Swift object storage. (Container) | Stable, deprecated, since 2.19 |
| [OpenTelemetry Metrics](opentelemetry-metrics-component.md) `camel-opentelemetry-metrics` | Record OpenTelemetry metrics (counters, distribution summaries and timers) from Camel routes. (Monitoring) | Stable, since 4.17 |
| [OptaPlanner](optaplanner-component.md) `camel-optaplanner` | Solve planning problems with OptaPlanner. (Workflow) | Stable, since 2.13 |
| [Paho](paho-component.md) `camel-paho` | Send and receive messages to and from MQTT 3.1 and 3.1.1 brokers using the Eclipse Paho MQTT client. (Messaging, IoT) | Stable, deprecated, since 2.16 |
| [Paho MQTT 5](paho-mqtt5-component.md) `camel-paho-mqtt5` | Send and receive messages to and from MQTT 5 brokers using the Eclipse Paho MQTT v5 client. (Messaging, IoT) | Stable, since 3.8 |
| [PDF](pdf-component.md) `camel-pdf` | Create PDF documents from text, append text to PDF documents, merge PDF files or extract the text of PDF documents. (Document, Transformation) | Stable, since 2.16 |
| [PGVector](pgvector-component.md) `camel-pgvector` | Store, delete and search vector embeddings in a PostgreSQL table with the pgvector extension. (Database, AI) | Stable, since 4.19 |
| [Pinecone](pinecone-component.md) `camel-pinecone` | Create and delete indexes and collections, and upsert, update, fetch, query and delete vectors in the Pinecone vector database. (Database, AI) | Stable, since 4.6 |
| [Platform HTTP](platform-http-component.md) `camel-platform-http` | Expose HTTP endpoints using the HTTP server available in the current platform. (HTTP) | Stable, since 3.0 |
| [PLC4X](plc4x-component.md) `camel-plc4x` | Read tags from and write tags to Programmable Logic Controllers (PLC) with Apache PLC4X. (IoT) | Stable, since 3.20 |
| [PostgreSQL Event](pgevent-component.md) `camel-pgevent` | Send and receive notifications on a PostgreSQL channel with the LISTEN and NOTIFY commands. (Database) | Stable, since 2.15 |
| [PostgreSQL Replication Slot](pg-replication-slot-component.md) `camel-pg-replication-slot` | Receive the changes of a PostgreSQL database from a logical replication slot. (Database) | Stable, since 3.0 |
| [PQC Algorithms](pqc-component.md) `camel-pqc` | Sign and verify messages, encapsulate and extract secret keys, and manage keys with post-quantum cryptography (PQC) algorithms. (Security) | Stable, since 4.12 |
| [Printer](lpr-component.md) `camel-printer` | Send documents as print jobs to local or network printers by using the Java Print Service API. (Document) | Stable, since 2.1 |
| [PubNub](pubnub-component.md) `camel-pubnub` | Send and receive messages over PubNub channels. (Cloud, IoT, Messaging) | Stable, since 2.19 |
| [Pulsar](pulsar-component.md) `camel-pulsar` | Send and receive messages to/from Apache Pulsar topics. (Messaging) | Stable, since 2.24 |
| [Qdrant](qdrant-component.md) `camel-qdrant` | Create, inspect and delete collections, and upsert, retrieve, delete and search points in the Qdrant vector database. (Database, AI) | Stable, since 4.5 |
| [Quartz](quartz-component.md) `camel-quartz` | Generate messages on a schedule using the cron and simple triggers of the Quartz Scheduler. (Scheduling) | Stable, since 2.12 |
| [QuickFix](quickfix-component.md) `camel-quickfix` | Send and receive Financial Information eXchange (FIX) messages over the FIX sessions of an embedded QuickFIX/J engine. (Messaging) | Stable, since 2.1 |
| [Reactive Streams](reactive-streams-component.md) `camel-reactive-streams` | Exchange messages with Reactive Streams Publishers and Subscribers, such as those of Reactor or RxJava, with backpressure. (Messaging) | Stable, since 2.19 |
| [REST OpenApi](rest-openapi-component.md) `camel-rest-openapi` | Call the operations of a REST API described by an OpenAPI 3.x specification, or serve the operations of a specification by routing each request to the route of its operationId. (REST, API) | Stable, since 3.1 |
| [REST Postman](rest-postman-component.md) `camel-rest-postman` | Call the REST APIs described by a Postman Collection, or serve its requests as a contract-first REST service. (REST, API) | Preview, since 4.23 |
| [Robot Framework](robotframework-component.md) `camel-robotframework` | Run Robot Framework test suites, passing the message body, headers and variables to the test cases as Robot Framework variables. (Testing) | Stable, since 3.0 |
| [RocketMQ](rocketmq-component.md) `camel-rocketmq` | Send messages to and receive messages from Apache RocketMQ topics. (Messaging) | Stable, since 3.20 |
| [RSS](rss-component.md) `camel-rss` | Poll an RSS feed and receive its entries as ROME SyndFeed objects. (Document) | Stable, since 2.0 |
| [Saga](saga-component.md) `camel-saga` | Complete or compensate the saga that an exchange takes part in through the Saga EIP. (Clustering) | Stable, since 2.21 |
| [Salesforce](salesforce-component.md) `camel-salesforce` | Send requests to the Salesforce REST, Bulk and Apex APIs, publish events with the Pub/Sub API, and receive events from the Streaming and Pub/Sub APIs. (Cloud, SaaS) | Stable, since 2.12 |
| [SAP NetWeaver](sap-netweaver-component.md) `camel-sap-netweaver` | Send HTTP GET requests to SAP NetWeaver Gateway OData services. (SaaS) | Stable, since 2.12 |
| [Schematron](schematron-component.md) `camel-schematron` | Validate XML payloads against ISO Schematron rules and report the result in SVRL. (Validation) | Stable, since 2.15 |
| [SCP](scp-component.md) `camel-jsch` | Copy files to remote hosts using the secure copy protocol (SCP). (File) | Stable, since 2.10 |
| [ServiceNow](servicenow-component.md) `camel-servicenow` | Query and change records, attachments, import sets and service catalog items of a ServiceNow instance through its REST API. (API, Cloud, Management) | Stable, since 2.18 |
| [Servlet](servlet-component.md) `camel-servlet` | Receive HTTP requests through a CamelHttpTransportServlet that runs in a Jakarta Servlet container, and reply to them. (HTTP) | Stable, since 2.0 |
| [SFTP](sftp-component.md) `camel-ftp` | Upload files to and download files from SFTP servers (the SSH File Transfer Protocol). (File) | Stable, since 1.1 |
| [Shell](shell-component.md) `camel-shell` | Receive the lines a user types at an interactive terminal prompt and print the reply of the route to the terminal. (API) | Stable, since 4.21 |
| [Simple JMS](sjms-component.md) `camel-sjms` | Send messages to and receive messages from a JMS queue or topic using the plain JMS 1.1 API, without Spring JMS. (Messaging) | Stable, since 2.11 |
| [Simple JMS2](sjms2-component.md) `camel-sjms2` | Send messages to and receive messages from a JMS queue or topic using the plain JMS 2.x API, without Spring JMS. (Messaging) | Stable, since 2.19 |
| [Slack](slack-component.md) `camel-slack` | Send messages to a Slack channel or user, and receive the new messages of a Slack conversation. (Social) | Stable, since 2.16 |
| [SMB](smb-component.md) `camel-smb` | Read and write files to Server Message Block (SMB) file shares. (File) | Stable, since 4.3 |
| [Smooks](smooks-component.md) `camel-smooks` | Transform, route and bind XML and non-XML data, such as EDI, CSV, JSON and YAML, with Smooks. (Transformation) | Stable, since 4.7 |
| [SMPP](smpp-component.md) `camel-smpp` | Send and receive SMS messages through an SMSC (Short Message Service Center) with the SMPP protocol. (Mobile) | Stable, since 2.2 |
| [SNMP](snmp-component.md) `camel-snmp` | Poll and walk SNMP (Simple Network Management Protocol) devices, and send and receive SNMP traps. (Monitoring) | Stable, since 2.1 |
| [Solr](solr-component.md) `camel-solr` | Index, search and delete documents in Apache Solr. (Search) | Stable, since 4.8 |
| [SPIFFE](spiffe-component.md) `camel-spiffe` | Fetch and validate SPIFFE workload identity (X.509-SVID and JWT-SVID) from the SPIFFE Workload API. (Security) | Preview, since 4.23 |
| [Splunk HEC](splunk-hec-component.md) `camel-splunk-hec` | Send events to Splunk using the HTTP Event Collector (HEC). (Monitoring) | Stable, since 3.3 |
| [Spring AI Chat](spring-ai-chat-component.md) `camel-spring-ai-chat` | Send prompts to a chat model through the Spring AI ChatClient and return the answer of the model. (AI) | Stable, since 4.17 |
| [Spring AI Embeddings](spring-ai-embeddings-component.md) `camel-spring-ai-embeddings` | Compute embedding vectors of text with a Spring AI EmbeddingModel. (AI) | Stable, since 4.17 |
| [Spring AI Image](spring-ai-image-component.md) `camel-spring-ai-image` | Generate images from a text prompt with a Spring AI ImageModel. (AI) | Stable, since 4.19 |
| [Spring AI Vector Store](spring-ai-vector-store-component.md) `camel-spring-ai-vector-store` | Store, delete and search documents in a vector database with Spring AI. (AI) | Stable, since 4.17 |
| [Spring Batch](spring-batch-component.md) `camel-spring-batch` | Launch Spring Batch jobs, with the message headers as the job parameters. (Workflow) | Stable, since 2.10 |
| [Spring Event](spring-event-component.md) `camel-spring` | Publish and receive the Spring ApplicationEvents of the Spring ApplicationContext. (Messaging) | Stable, since 1.4 |
| [Spring JDBC](spring-jdbc-component.md) `camel-spring-jdbc` | Execute the SQL statement of the message body on a database through a JDBC DataSource, using the connection of the current Spring transaction when there is one. (Database) | Stable, since 3.10 |
| [Spring LDAP](spring-ldap-component.md) `camel-spring-ldap` | Search, add, modify and delete entries of an LDAP directory, and authenticate users against it, through a Spring LDAP LdapTemplate. (Security) | Stable, since 2.11 |
| [Spring RabbitMQ](spring-rabbitmq-component.md) `camel-spring-rabbitmq` | Send and receive messages from RabbitMQ using Spring AMQP. (Messaging) | Stable, since 3.8 |
| [Spring Redis](spring-redis-component.md) `camel-spring-redis` | Send commands to Redis and receive the messages of Redis Pub/Sub channels, using Spring Data Redis. (Cache) | Stable, since 2.11 |
| [Spring WebService](spring-ws-component.md) `camel-spring-ws` | Expose SOAP services, or send requests to SOAP services, using Spring Web Services. (Web Service) | Stable, since 2.6 |
| [SQL](sql-component.md) `camel-sql` | Perform SQL queries using Spring JDBC. (Database) | Stable, since 1.4 |
| [SQL Stored Procedure](sql-stored-component.md) `camel-sql` | Perform SQL queries as a JDBC Stored Procedures using Spring JDBC. (Database) | Stable, since 2.17 |
| [SSH](ssh-component.md) `camel-ssh` | Execute commands on remote hosts using SSH. (File) | Stable, since 2.10 |
| [State Store](state-store-component.md) `camel-state-store` | Store, get and delete key-value entries in a pluggable KeyValueRepository, such as an in-memory store or a shared cache. (Cache) | Preview, since 4.23 |
| [StAX](stax-component.md) `camel-stax` | Parse XML payloads with a StAX reader and send the parse events to a SAX ContentHandler. (Transformation) | Stable, since 2.9 |
| [Stitch](stitch-component.md) `camel-stitch` | Send batches of records to the Stitch Import API, which loads them into a table of the destination data warehouse. (Cloud, API, SaaS, Big Data) | Stable, since 3.8 |
| [String Template](string-template-component.md) `camel-stringtemplate` | Render a StringTemplate (ST4) template with the data of the message and use the text it writes as the new message body. (Transformation, Script) | Stable, since 1.2 |
| [Stripe](stripe-component.md) `camel-stripe` | Create, retrieve, update, delete and list Stripe objects, such as customers, payment intents and subscriptions. (SaaS, Finance) | Preview, since 4.17 |
| [Tahu](tahu-summary.md) `camel-tahu` | Sparkplug B Edge Node and Host Application support over MQTT using Eclipse Tahu (IoT, Messaging) | Preview, since 4.8 |
| [Tahu Edge Node / Device](tahu-edge-component.md) `camel-tahu` | Publish the Sparkplug B messages of Edge Nodes and Devices to MQTT servers using Eclipse Tahu. (Messaging, IoT, Monitoring) | Stable, since 4.8 |
| [Tahu Host Application](tahu-host-component.md) `camel-tahu` | Receive Sparkplug B messages and metrics from MQTT servers as a Host Application using Eclipse Tahu. (Messaging, IoT, Monitoring) | Stable, since 4.8 |
| [Telegram](telegram-component.md) `camel-telegram` | Send and receive messages using the Telegram Bot API. (Cloud, API, Chat) | Stable, since 2.18 |
| [TensorFlow Serving](tensorflow-serving-component.md) `camel-tensorflow-serving` | Run inference on the models of a TensorFlow Serving model server over gRPC, and get their status and metadata. (AI) | Stable, since 4.10 |
| [Thrift](thrift-component.md) `camel-thrift` | Call and expose remote procedures (RPC) of Apache Thrift services. (RPC, Transformation) | Stable, since 2.20 |
| [Thymeleaf](thymeleaf-component.md) `camel-thymeleaf` | Transform messages using a Thymeleaf template. (Transformation) | Stable, since 4.1 |
| [Tika](tika-component.md) `camel-tika` | Detect the media type of documents, or parse them to extract their content and metadata, using Apache Tika. (Document, Transformation) | Stable, since 2.19 |
| [Twilio](twilio-component.md) `camel-twilio` | Send SMS and MMS messages, make phone calls and manage the resources of a Twilio account, such as phone numbers, recordings and SIP domains, with the Twilio REST API. (API, Messaging, Cloud) | Stable, since 2.20 |
| [Twitter Direct Message](twitter-directmessage-component.md) `camel-twitter` | Send and receive Twitter direct messages. (SaaS, Social) | Stable, deprecated, since 2.10 |
| [Twitter Search](twitter-search-component.md) `camel-twitter` | Search for tweets with the Twitter search API. (SaaS, Social) | Stable, deprecated, since 2.10 |
| [Twitter Timeline](twitter-timeline-component.md) `camel-twitter` | Post tweets and receive the tweets of a home, mentions, user or list timeline. (SaaS, Social) | Stable, deprecated, since 2.10 |
| [TypeSafe AI](typesafe-ai-component.md) `camel-typesafe-ai` | Ask the TypeSafe AI decision API yes/no, choice and score questions about text or JSON data. (AI) | Preview, since 4.23 |
| [Undertow](undertow-component.md) `camel-undertow` | Expose HTTP and WebSocket endpoints, and send requests to HTTP servers or messages to the connected WebSocket peers. (HTTP, Networking) | Stable, since 2.16 |
| [Velocity](velocity-component.md) `camel-velocity` | Render a Velocity template with the data of the message and use the text it writes as the new message body. (Transformation) | Stable, since 1.2 |
| [Vert.x](vertx-component.md) `camel-vertx` | Send and receive messages to and from an address on the Vert.x event bus. (Messaging) | Stable, since 2.12 |
| [Vert.x HTTP Client](vertx-http-component.md) `camel-vertx-http` | Send requests to external HTTP servers using Vert.x (HTTP) | Stable, since 3.5 |
| [Vert.x MQTT](vertx-mqtt-component.md) `camel-vertx-mqtt` | Send and receive messages with an MQTT 3.1.1 or MQTT 5 broker, using the Vert.x MQTT client. (Messaging, IoT) | Preview, since 4.24 |
| [Vert.x WebSocket](vertx-websocket-component.md) `camel-vertx-websocket` | Receive and send WebSocket messages with Vert.x, as a WebSocket server or as a client of a remote WebSocket server. (HTTP, Networking) | Stable, since 3.5 |
| [Weather](weather-component.md) `camel-weather` | Query the current weather and weather forecasts from OpenWeatherMap. (API) | Stable, since 2.12 |
| [Weaviate](weaviate-component.md) `camel-weaviate` | Create and delete collections, and create, update, delete, fetch, search and count objects in a Weaviate vector database. (Database, AI) | Stable, since 4.12 |
| [Web3j Ethereum Blockchain](web3j-component.md) `camel-web3j` | Call the JSON-RPC API of an Ethereum node with web3j, and receive new blocks, transactions and logs from it. (Blockchain) | Stable, since 2.22 |
| [Webhook](webhook-component.md) `camel-webhook` | Receive the push notifications of a webhook provider over HTTP for a Camel component that supports webhooks. (Cloud) | Stable, since 3.0 |
| [WhatsApp](whatsapp-component.md) `camel-whatsapp` | Send messages to WhatsApp, and receive its events in webhook mode. (Cloud, API, Chat) | Stable, since 3.19 |
| [WordPress](wordpress-component.md) `camel-wordpress` | Read, create, update and delete the posts and users of a WordPress site with the WordPress REST API. (Cloud, API, CMS) | Stable, since 2.21 |
| [Workday](workday-component.md) `camel-workday` | Read custom reports through Workday Report-as-a-Service (RaaS) and resources of the Workday REST API. (Cloud, API, SaaS) | Stable, since 3.1 |
| [XChange](xchange-component.md) `camel-xchange` | Query the market data, the currency metadata and the account data of cryptocurrency exchanges with XChange. (Blockchain) | Stable, since 2.21 |
| [XJ](xj-component.md) `camel-xj` | Transform JSON to XML and XML to JSON with an XSLT stylesheet. (Transformation) | Stable, since 3.0 |
| [XML Security Sign](xmlsecurity-sign-component.md) `camel-xmlsecurity` | Sign an XML document or plain text with an enveloped, enveloping or detached XML signature. (Security, Transformation) | Stable, since 2.12 |
| [XML Security Verify](xmlsecurity-verify-component.md) `camel-xmlsecurity` | Verify the XML signatures of an XML document and return the signed content. (Security, Transformation) | Stable, since 2.12 |
| [XMPP](xmpp-component.md) `camel-xmpp` | Send and receive XMPP (Jabber) messages, in private chats and in multi-user chat rooms. (Chat, Messaging) | Stable, since 1.0 |
| [XQuery](xquery-component.md) `camel-saxon` | Query and/or transform XML payloads using XQuery and Saxon. (Transformation) | Stable, since 1.0 |
| [Zendesk](zendesk-component.md) `camel-zendesk` | Manage tickets, users, organizations and other resources of Zendesk Support through the Zendesk REST API. (Cloud, API, SaaS) | Stable, since 2.19 |
| [ZooKeeper](zookeeper-component.md) `camel-zookeeper` | Read, write, delete and watch the znodes of an Apache ZooKeeper cluster. (Clustering, Management, Big Data) | Stable, since 2.9 |
| [ZooKeeper Master](zookeeper-master-component.md) `camel-zookeeper-master` | Run the consumer of an endpoint on only one node of a cluster, the master elected with ZooKeeper, with failover to another node when the master goes away. (Clustering, Management, Big Data) | Stable, since 2.19 |