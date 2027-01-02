# Component Starters

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

There are unused json files.

## Statistics

If this section appears in the (failed) website build, there is a mismatch between the camel spring boot starter json files, which are used to generate the spring-boot section of main camel component documentation, and the names used in those main camel component documentation pages. The names of the unused spring boot starter json files are listed below. Each of these needs to be used in a component doc page as the `camel-spring-boot-name` header attribute, like this:

```adoc
:camel-spring-boot-name: springdoc
```

There are 423 spring boot starter json files.

Of these 0 are used in components, dataformats, etc.

> **Note**
> Cluster service starters (consul, file, infinispan, jgroups-raft, kubernetes, zookeeper) are documented in the [Cluster Services](#_cluster_services) section below.

### Unused spring-boot-starter names

a2a

activemq

activemq6

ai-observability

ai-resource

ai-tool

alibaba-eventbridge

alibaba-fc

alibaba-kms

alibaba-mns

alibaba-oss

alibaba-ots

alibaba-sls

alibaba-sms

amqp

arangodb

as2

asn1

asterisk

atmosphere-websocket

atom

avro-rpc

avro

aws-bedrock

aws-cloudtrail

aws-config

aws-parameter-store

aws-secrets-manager

aws-security-hub

aws2-athena

aws2-comprehend

aws2-cw

aws2-ddb

aws2-ec2

aws2-ecs

aws2-eks

aws2-eventbridge

aws2-iam

aws2-kinesis

aws2-kms

aws2-lambda

aws2-mq

aws2-msk

aws2-polly

aws2-redshift

aws2-rekognition

aws2-s3-vectors

aws2-s3

aws2-ses

aws2-sns

aws2-sqs

aws2-step-functions

aws2-sts

aws2-textract

aws2-timestream

aws2-transcribe

aws2-translate

azure-cosmosdb

azure-eventgrid

azure-eventhubs

azure-files

azure-functions

azure-iothub

azure-key-vault

azure-servicebus

azure-storage-blob

azure-storage-datalake

azure-storage-queue

barcode

base64

bean-validator

bean

beanio

bindy

bonita

box

braintree

browse

caffeine

camunda

cassandraql

cbor

chatscript

chunk

clickhouse

clickup

cm-sms

coap

cometd

consul-cluster-service

consul

controlbus

core

couchbase

couchdb

cron

crypto-pgp

crypto

csv

cxf-rest

cxf-soap

cxf-transport

cyberark-vault

dapr

dataformat

dataset

datasonnet

debezium-db2

debezium-mongodb

debezium-mysql

debezium-oracle

debezium-postgres

debezium-sqlserver

debug

dfdl

dhis2

direct

disruptor

djl

dns

docker

docling

drill

dropbox

duckdb

dynamic-router

ehcache

elasticsearch-rest-client

elasticsearch

event

exec

fastjson

fhir

file-cluster-service

file-watch

file

flatpack

flink

flowable

fop

fory

freemarker

ftp

geocoder

git

github2

google-bigquery

google-calendar

google-drive

google-firestore

google-functions

google-mail

google-pubsub

google-secret-manager

google-sheets

google-speech-to-text

google-storage

google-text-to-speech

google-vertexai

google-vision

graphql

grok

groovy

grpc

gson

hashicorp-vault

hazelcast

hibernate

hivemq

hl7

http

huaweicloud-dms

huaweicloud-frs

huaweicloud-functiongraph

huaweicloud-iam

huaweicloud-imagerecognition

huaweicloud-obs

huaweicloud-smn

huggingface

ibm-cos

ibm-secrets-manager

ibm-watson-discovery

ibm-watson-language

ibm-watson-speech-to-text

ibm-watson-text-to-speech

ibm-watsonx-ai

ibm-watsonx-data

ical

iggy

ignite

infinispan-cluster-service

infinispan-embedded

infinispan

influxdb

influxdb2

iso8583

jackson-avro

jackson-protobuf

jackson

jackson3-avro

jackson3-protobuf

jackson3

jackson3xml

jacksonxml

jactl

jasypt

javascript

jaxb

jcache

jcr

jdbc

jetty

jfr

jgroups-raft-cluster-service

jgroups-raft

jgroups

jira

jms

jmx

jolt

jooq

joor

jpa

jq

jsch

jslt

json-validator

jsonapi

jsonata

jsonb

jsonpath

jt400

jte

kafka-share

kafka

kamelet

keycloak

knative

kserve

kubernetes-cluster-service

kubernetes

kudu

langchain4j-agent

langchain4j-chat

langchain4j-embeddings

langchain4j-embeddingstore

langchain4j-ingest

langchain4j-web-search

language

ldap

ldif

log

lra

lucene

lumberjack

lzf

mail

mapstruct

master

mcp-server

mdc

metrics

micrometer-observability

micrometer

milo

milvus

mina-sftp

mina

minio

mllp

mock

mongodb-gridfs

mongodb

mtconnect

mustache

mvel

mybatis

nats

neo4j

netty-http

netty

oaipmh

observation

ocsf

odata

olingo2

olingo4

once

opa

openai

openapi-java

openfeature

openfga

opensearch

openstack

opentelemetry-metrics

opentelemetry

opentelemetry2

optaplanner

paho-mqtt5

paho

parquet-avro

pdf

pg-replication-slot

pgevent

pgvector

pinecone

platform-http

plc4x

pqc

printer

protobuf

pubnub

pulsar

python

python3

qdrant

quartz

quickfix

quickjs

reactive-streams

reactor

ref

resilience4j

rest-openapi

rest-postman

rest

robotframework

rocketmq

rss

rxjava

saga

salesforce

sap-netweaver

saxon

scheduler

schematron

seda

servicenow

servlet

shell

shiro

sjms

sjms2

slack

smb

smooks

smpp

snakeyaml

snmp

soap

solr

spiffe

splunk-hec

spring-ai-chat

spring-ai-embeddings

spring-ai-image

spring-ai-vector-store

spring-batch

spring-jdbc

spring-ldap

spring-rabbitmq

spring-redis

spring-security

spring-ws

spring

springdoc

sql

ssh

state-store

stax

stitch

stream

stringtemplate

stripe

stub

swift

syslog

tahu

tarfile

telegram

telemetry-dev

tensorflow-serving

thrift

thymeleaf

tika

timer

toon

twilio

twitter

typesafe-ai

ubl

undertow-spring-security

undertow

univocity-parsers

validator

velocity

vertx-http

vertx-mqtt

vertx-websocket

vertx

wasm

weather

weaviate

web3j

webhook

whatsapp

wordpress

workday

xchange

xj

xmlsecurity

xmpp

xpath

xsd-json

xslt-saxon

xslt

zendesk

zip-deflater

zipfile

zookeeper-cluster-service

zookeeper-master

zookeeper

## Camel Spring Boot

Apache Camel Spring Boot supports the following Camel artifacts as Spring Boot Starters

## Camel Components

Number of Camel components: 0 in 0 JAR artifacts (0 deprecated)

    
| Component | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |

### Non-Spring-Boot Components

    
| Component | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [A2A](../../components/next/a2a-component.md) | camel-a2a-starter | Preview | 4.21 | Expose a route as an agent and call remote agents with the Agent2Agent (A2A) protocol. |
| [ActiveMQ 5.x](../../components/next/activemq-component.md) | camel-activemq-starter | Stable | 1.0 | Send messages to and receive messages from an Apache ActiveMQ Classic 5.x broker with the ActiveMQ Classic JMS client. |
| [ActiveMQ 6.x](../../components/next/activemq6-component.md) | camel-activemq6-starter | Stable | 4.7 | Send messages to and consume messages from Apache ActiveMQ Classic 6.x brokers, using the JMS component with the ActiveMQ Classic client. |
| [AI Guardrail](../../components/next/ai-guardrail-component.md) | camel-ai-guardrail-starter | Preview | 4.25 | A Camel route that checks the user text before it reaches an AI model, or the answer of the model. |
| [AI Prompt](../../components/next/ai-prompt-component.md) | camel-ai-prompt-starter | Preview | 4.24 | Expose a Camel route as a prompt that MCP clients list and get through the Camel MCP server. |
| [AI Resource](../../components/next/ai-resource-component.md) | camel-ai-resource-starter | Preview | 4.23 | Expose a Camel route as a read-only resource that MCP clients list and read through the Camel MCP server. |
| [AI Tool](../../components/next/ai-tool-component.md) | camel-ai-tool-starter | Preview | 4.22 | Expose a Camel route as a tool that a model calls through a Camel AI producer, or that MCP clients call through the Camel MCP server. |
| [Alibaba EventBridge](../../components/next/alibaba-eventbridge-component.md) | camel-alibaba-eventbridge-starter | Preview | 4.23 | Publish events to Alibaba Cloud EventBridge. |
| [Alibaba Function Compute (FC)](../../components/next/alibaba-fc-component.md) | camel-alibaba-fc-starter | Preview | 4.23 | Invoke serverless functions on Alibaba Cloud Function Compute (FC). |
| [Alibaba Key Management Service (KMS)](../../components/next/alibaba-kms-component.md) | camel-alibaba-kms-starter | Preview | 4.23 | Encrypt and decrypt data using Alibaba Cloud Key Management Service (KMS). |
| [Alibaba Object Storage Service (OSS)](../../components/next/alibaba-oss-component.md) | camel-alibaba-oss-starter | Preview | 4.23 | Store and retrieve objects in Alibaba Cloud Object Storage Service (OSS). |
| [Alibaba Short Message Service (SMS)](../../components/next/alibaba-sms-component.md) | camel-alibaba-sms-starter | Preview | 4.23 | Send SMS messages using Alibaba Cloud Short Message Service (SMS). |
| [Alibaba Simple Log Service (SLS)](../../components/next/alibaba-sls-component.md) | camel-alibaba-sls-starter | Preview | 4.23 | Write logs, query logs, and list Logstores on Alibaba Cloud Simple Log Service (SLS). |
| [Alibaba Simple Message Queue (SMQ)](../../components/next/alibaba-mns-component.md) | camel-alibaba-mns-starter | Preview | 4.23 | Send and receive messages using Alibaba Cloud Simple Message Queue (SMQ, formerly MNS). |
| [Alibaba Tablestore (OTS)](../../components/next/alibaba-ots-component.md) | camel-alibaba-ots-starter | Preview | 4.23 | Perform row operations on Alibaba Cloud Tablestore (OTS). |
| [AMQP](../../components/next/amqp-component.md) | camel-amqp-starter | Stable | 1.2 | Send and receive messages over AMQP 1.0 with the Apache Qpid JMS client. |
| [Apicurio Registry](../../components/next/apicurio-registry-component.md) | camel-apicurio-registry-starter | Preview | 4.24 | Manage groups, artifacts and artifact versions in Apicurio Registry 3.x, and poll for new versions of an artifact. |
| [ArangoDb](../../components/next/arangodb-component.md) | camel-arangodb-starter | Stable | 3.5 | Store, find, update and delete documents, vertices and edges in an ArangoDB database, and run AQL queries. |
| [AS2](../../components/next/as2-component.md) | camel-as2-starter | Stable | 2.22 | Send and receive EDI messages over HTTP with the AS2 protocol (RFC 4130). |
| [Asterisk](../../components/next/asterisk-component.md) | camel-asterisk-starter | Stable | 2.18 | Receive events from an Asterisk PBX server and send actions to it over the Asterisk Manager Interface (AMI). |
| [Atmosphere Websocket](../../components/next/atmosphere-websocket-component.md) | camel-atmosphere-websocket-starter | Stable | 2.14 | Receive messages from WebSocket clients that connect to a CamelWebSocketServlet with the Atmosphere framework, and send messages to them. |
| [Atom](../../components/next/atom-component.md) | camel-atom-starter | Stable | 1.2 | Poll an Atom feed and receive its entries. |
| [Avro RPC](../../components/next/avro-component.md) | camel-avro-rpc-starter | Stable | 2.10 | Call and expose Apache Avro RPC services over HTTP or Netty. |
| [AWS Athena](../../components/next/aws2-athena-component.md) | camel-aws2-athena-starter | Stable | 3.4 | Run SQL queries with AWS Athena and read the state and the results of query executions. |
| [AWS Bedrock](../../components/next/aws-bedrock-component.md) | camel-aws-bedrock-starter | Stable | 4.5 | Invoke Amazon Bedrock foundation models with the InvokeModel and Converse APIs, and check content with Bedrock guardrails. |
| [AWS Bedrock Agent](../../components/next/aws-bedrock-agent-component.md) | camel-aws-bedrock-starter | Stable | 4.5 | Start and list the ingestion jobs that sync a data source into an Amazon Bedrock knowledge base, and poll the status of one. |
| [AWS Bedrock Agent Runtime](../../components/next/aws-bedrock-agent-runtime-component.md) | camel-aws-bedrock-starter | Stable | 4.5 | Query Amazon Bedrock knowledge bases, and invoke Amazon Bedrock agents, inline agents and flows. |
| [AWS CloudTrail](../../components/next/aws-cloudtrail-component.md) | camel-aws-cloudtrail-starter | Stable | 3.19 | Receive the management events of an AWS account from Amazon CloudTrail. |
| [AWS CloudWatch](../../components/next/aws2-cw-component.md) | camel-aws2-cw-starter | Stable | 3.1 | Send metric data to Amazon CloudWatch, list metrics and describe alarms. |
| [AWS Comprehend](../../components/next/aws2-comprehend-component.md) | camel-aws2-comprehend-starter | Stable | 4.18 | Analyze text with Amazon Comprehend: detect its dominant language, entities, key phrases, sentiment, syntax, personal data (PII) and toxic content, or classify it with a document classifier endpoint. |
| [AWS Config Service](../../components/next/aws-config-component.md) | camel-aws-config-starter | Stable | 4.3 | Create, update and delete AWS Config rules and conformance packs, and describe the compliance of the rules. |
| [AWS DynamoDB](../../components/next/aws2-ddb-component.md) | camel-aws2-ddb-starter | Stable | 3.1 | Store and retrieve data from AWS DynamoDB. |
| [AWS DynamoDB Streams](../../components/next/aws2-ddbstream-component.md) | camel-aws2-ddb-starter | Stable | 3.1 | Receive the change records of a table from AWS DynamoDB Streams. |
| [AWS Elastic Compute Cloud (EC2)](../../components/next/aws2-ec2-component.md) | camel-aws2-ec2-starter | Stable | 3.1 | Launch, start, stop, reboot, terminate, describe, monitor and tag instances in AWS Elastic Compute Cloud (EC2). |
| [AWS Elastic Container Service (ECS)](../../components/next/aws2-ecs-component.md) | camel-aws2-ecs-starter | Stable | 3.1 | Create, describe, list and delete clusters of AWS Elastic Container Service (ECS). |
| [AWS Elastic Kubernetes Service (EKS)](../../components/next/aws2-eks-component.md) | camel-aws2-eks-starter | Stable | 3.1 | Create, describe, list and delete clusters of Amazon Elastic Kubernetes Service (EKS). |
| [AWS Eventbridge](../../components/next/aws2-eventbridge-component.md) | camel-aws2-eventbridge-starter | Stable | 3.6 | Send events to AWS EventBridge, manage the rules and targets of an event bus, and receive the events of a rule through an Amazon SQS queue. |
| [AWS Identity and Access Management (IAM)](../../components/next/aws2-iam-component.md) | camel-aws2-iam-starter | Stable | 3.1 | Manage users, groups, roles, managed policies, access keys and instance profiles in AWS Identity and Access Management (IAM). |
| [AWS Key Management Service (KMS)](../../components/next/aws2-kms-component.md) | camel-aws2-kms-starter | Stable | 3.1 | Create, describe, list, enable, disable and schedule the deletion of keys, and encrypt, decrypt and generate data keys, in AWS Key Management Service (KMS). |
| [AWS Kinesis](../../components/next/aws2-kinesis-component.md) | camel-aws2-kinesis-starter | Stable | 3.2 | Send records to and receive records from Amazon Kinesis Data Streams. |
| [AWS Kinesis Firehose](../../components/next/aws2-kinesis-firehose-component.md) | camel-aws2-kinesis-starter | Stable | 3.2 | Send records to Amazon Data Firehose and manage its delivery streams. |
| [AWS Lambda](../../components/next/aws2-lambda-component.md) | camel-aws2-lambda-starter | Stable | 3.2 | Manage and invoke AWS Lambda functions. |
| [AWS Managed Streaming for Apache Kafka (MSK)](../../components/next/aws2-msk-component.md) | camel-aws2-msk-starter | Stable | 3.1 | Create, describe, delete and list clusters in Amazon Managed Streaming for Apache Kafka (MSK). |
| [AWS MQ](../../components/next/aws2-mq-component.md) | camel-aws2-mq-starter | Stable | 3.1 | Create, describe, update, reboot, delete and list brokers in Amazon MQ. |
| [AWS Parameter Store](../../components/next/aws-parameter-store-component.md) | camel-aws-parameter-store-starter | Stable | 4.17 | Manage parameters using AWS Systems Manager (SSM) Parameter Store. |
| [AWS Polly](../../components/next/aws2-polly-component.md) | camel-aws2-polly-starter | Stable | 4.18 | Synthesize speech from text or SSML with Amazon Polly, and manage its pronunciation lexicons and speech synthesis tasks. |
| [AWS RedshiftData](../../components/next/aws2-redshift-data-component.md) | camel-aws2-redshift-starter | Stable | 4.1 | Run SQL statements and read database metadata in Amazon Redshift through the Amazon Redshift Data API. |
| [AWS Rekognition](../../components/next/aws2-rekognition-component.md) | camel-aws2-rekognition-starter | Stable | 4.17 | Analyze images with Amazon Rekognition: detect faces, labels, moderation labels, text, celebrities and protective equipment, compare and search faces, and manage face collections, users and media analysis jobs. |
| [AWS S3 Storage Service](../../components/next/aws2-s3-component.md) | camel-aws2-s3-starter | Stable | 3.2 | Store and retrieve objects from AWS S3 Storage Service. |
| [AWS S3 Vectors](../../components/next/aws2-s3-vectors-component.md) | camel-aws2-s3-vectors-starter | Stable | 4.17 | Store and query vector embeddings using AWS S3 Vectors with similarity search. |
| [AWS Secrets Manager](../../components/next/aws-secrets-manager-component.md) | camel-aws-secrets-manager-starter | Stable | 3.9 | Create, get, list, update, rotate, replicate, delete and restore secrets in AWS Secrets Manager. |
| [AWS Security Hub](../../components/next/aws-security-hub-component.md) | camel-aws-security-hub-starter | Stable | 4.18 | Import, query and update security findings in AWS Security Hub. |
| [AWS Security Token Service (STS)](../../components/next/aws2-sts-component.md) | camel-aws2-sts-starter | Stable | 3.5 | Get temporary AWS credentials from AWS Security Token Service (STS) by assuming an IAM role or with a session or federation token. |
| [AWS Simple Email Service (SES)](../../components/next/aws2-ses-component.md) | camel-aws2-ses-starter | Stable | 3.1 | Send emails through Amazon Simple Email Service (SES). |
| [AWS Simple Notification System (SNS)](../../components/next/aws2-sns-component.md) | camel-aws2-sns-starter | Stable | 3.1 | Publish messages to a topic of Amazon Simple Notification Service (SNS). |
| [AWS Simple Queue Service (SQS)](../../components/next/aws2-sqs-component.md) | camel-aws2-sqs-starter | Stable | 3.1 | Send messages to and receive messages from a queue of Amazon Simple Queue Service (SQS). |
| [AWS StepFunctions](../../components/next/aws2-step-functions-component.md) | camel-aws2-step-functions-starter | Stable | 4.0 | Manage the state machines and activities of AWS Step Functions, and start, stop and inspect their executions. |
| [AWS Textract](../../components/next/aws2-textract-component.md) | camel-aws2-textract-starter | Stable | 4.15 | Detect the text of documents and analyze their forms, tables, invoices and receipts with Amazon Textract. |
| [AWS Timestream](../../components/next/aws2-timestream-component.md) | camel-aws2-timestream-starter | Stable-deprecated | 4.1 | Write records to and query the time-series data of Amazon Timestream for LiveAnalytics, and manage its databases, tables, batch load tasks and scheduled queries. |
| [AWS Transcribe](../../components/next/aws2-transcribe-component.md) | camel-aws2-transcribe-starter | Stable | 4.15 | Transcribe speech in audio and video files in S3 to text with Amazon Transcribe, and manage its custom vocabularies, vocabulary filters and language models. |
| [AWS Translate](../../components/next/aws2-translate-component.md) | camel-aws2-translate-starter | Stable | 3.1 | Translate text from a source language into a target language with Amazon Translate. |
| [Azure CosmosDB](../../components/next/azure-cosmosdb-component.md) | camel-azure-cosmosdb-starter | Stable | 3.10 | Store, read and query items in Azure Cosmos DB, and receive the changes of a container from its change feed. |
| [Azure Event Grid](../../components/next/azure-eventgrid-component.md) | camel-azure-eventgrid-starter | Stable | 4.17 | Send events to Azure Event Grid topics. |
| [Azure Event Hubs](../../components/next/azure-eventhubs-component.md) | camel-azure-eventhubs-starter | Stable | 3.5 | Send events to and receive events from Azure Event Hubs over AMQP. |
| [Azure Files](../../components/next/azure-files-component.md) | camel-azure-files-starter | Preview | 3.22 | Read files from and write files to a file share in Azure Files. |
| [Azure Functions](../../components/next/azure-functions-component.md) | camel-azure-functions-starter | Stable | 4.19 | Invoke and manage Azure Functions. |
| [Azure IoT Hub](../../components/next/azure-iothub-component.md) | camel-azure-iothub-starter | Preview | 4.24 | Send device-to-cloud telemetry messages and device twin reported properties to Azure IoT Hub. |
| [Azure Key Vault](../../components/next/azure-key-vault-component.md) | camel-azure-key-vault-starter | Stable | 3.17 | Create, get, update, delete and purge secrets in Azure Key Vault. |
| [Azure ServiceBus](../../components/next/azure-servicebus-component.md) | camel-azure-servicebus-starter | Stable | 3.12 | Send and receive messages to/from Azure Service Bus. |
| [Azure Storage Blob Service](../../components/next/azure-storage-blob-component.md) | camel-azure-storage-blob-starter | Stable | 3.3 | Store, retrieve and manage blobs in Azure Blob Storage. |
| [Azure Storage Data Lake Service](../../components/next/azure-storage-datalake-component.md) | camel-azure-storage-datalake-starter | Stable | 3.8 | Sends and receives files to/from Azure Data Lake Storage. |
| [Azure Storage Queue Service](../../components/next/azure-storage-queue-component.md) | camel-azure-storage-queue-starter | Stable | 3.3 | Send messages to and receive messages from the queues of Azure Queue Storage. |
| [Bean](../../components/next/bean-component.md) | camel-bean-starter | Stable | 1.0 | Invoke a method of a Java bean, looked up by name in the Camel registry or created from a class name. |
| [Bean Validator](../../components/next/bean-validator-component.md) | camel-bean-validator-starter | Stable | 2.3 | Validate the message body against its Jakarta Bean Validation constraints, failing with a BeanValidationException on a violation. |
| [Bonita](../../components/next/bonita-component.md) | camel-bonita-starter | Stable | 2.19 | Start cases of processes in a remote Bonita engine through its REST API. |
| [Box](../../components/next/box-component.md) | camel-box-starter | Stable | 2.14 | Upload, download and manage the files, folders, comments, collaborations, tasks, groups and users of Box, and receive the events of a Box user. |
| [Braintree](../../components/next/braintree-component.md) | camel-braintree-starter | Stable | 2.17 | Process payments and manage customers, payment methods, subscriptions and disputes with the Braintree payment gateway. |
| [Browse](../../components/next/browse-component.md) | camel-browse-starter | Stable | 1.3 | Keep the messages sent to the endpoint in memory, so that tests, tools and the developer console can browse them. |
| [Caffeine Cache](../../components/next/caffeine-cache-component.md) | camel-caffeine-starter | Stable | 2.20 | Store, get and invalidate entries in a local Caffeine cache. |
| [Caffeine LoadCache](../../components/next/caffeine-loadcache-component.md) | camel-caffeine-starter | Stable | 2.20 | Store, get and invalidate entries in a local Caffeine LoadingCache, which loads missing entries with a CacheLoader. |
| [Camunda](../../components/next/camunda-component.md) | camel-camunda-starter | Preview | 4.19 | Start process instances, publish messages, deploy resources and work on jobs of a Camunda 8 cluster. |
| [Cassandra CQL](../../components/next/cql-component.md) | camel-cassandraql-starter | Stable | 2.15 | Query and update an Apache Cassandra database with CQL statements. |
| [Cedar](../../components/next/cedar-component.md) | camel-cedar-starter | Preview | 4.24 | Evaluate embedded Cedar policies to decide whether a principal may perform an action on a resource, and record the allow, deny or error outcome on the exchange. |
| [ChatScript](../../components/next/chatscript-component.md) | camel-chatscript-starter | Stable | 3.0 | Send a message to a bot on a ChatScript server and receive the reply of the bot. |
| [Chunk](../../components/next/chunk-component.md) | camel-chunk-starter | Stable | 2.15 | Transform a message into text with a Chunk template. |
| [Citrus](../../components/next/citrus-component.md) | camel-test-citrus-starter | Preview | 4.24 | Validate the exchanges a route sends against expected messages with Citrus message validation, and reply with simulated responses, in route tests. |
| [Class](../../components/next/class-component.md) | camel-bean-starter | Stable | 2.4 | Invoke a method of a Java bean given by its fully qualified class name. |
| [ClickHouse](../../components/next/clickhouse-component.md) | camel-clickhouse-starter | Stable | 4.22 | Insert data into tables of the ClickHouse columnar database and run SQL queries. |
| [ClickUp](../../components/next/clickup-component.md) | camel-clickup-starter | Preview | 4.9 | Receive events from a ClickUp Workspace through a webhook. |
| [CM SMS Gateway](../../components/next/cm-sms-component.md) | camel-cm-sms-starter | Stable | 2.18 | Send SMS messages via the CM.com SMS Gateway. |
| [CoAP](../../components/next/coap-component.md) | camel-coap-starter | Stable | 2.16 | Send and receive messages to/from CoAP (Constrained Application Protocol) capable devices. |
| [CometD](../../components/next/cometd-component.md) | camel-cometd-starter | Stable | 2.0 | Publish messages to web clients and receive their messages with the CometD/Bayeux protocol, through an embedded Jetty server. |
| [Consul](../../components/next/consul-component.md) | camel-consul-starter | Stable | 2.18 | Read, write and watch keys and events in Consul, and query or register its services, nodes, health checks and sessions. |
| [Control Bus](../../components/next/controlbus-component.md) | camel-controlbus-starter | Stable | 2.11 | Manage and monitor Camel routes. |
| [Couchbase](../../components/next/couchbase-component.md) | camel-couchbase-starter | Stable | 2.19 | Poll documents from a Couchbase bucket with SQL++ (N1QL) or view queries, and store, get or remove documents by id. |
| [CouchDB](../../components/next/couchdb-component.md) | camel-couchdb-starter | Stable | 2.11 | Receive the changes of a CouchDB database from its \_changes feed, and save, get and delete documents in a CouchDB database. |
| [Cron](../../components/next/cron-component.md) | camel-cron-starter | Stable | 3.1 | Trigger events at the times of a cron expression, using a cron implementation such as camel-quartz or camel-spring. |
| [Crypto (JCE)](../../components/next/crypto-component.md) | camel-crypto-starter | Stable | 2.3 | Sign message bodies and verify their signatures with java.security.Signature of the Java Cryptography Architecture. |
| [CXF](../../components/next/cxf-component.md) | camel-cxf-soap-starter | Stable | 1.0 | Expose SOAP services, or invoke operations of SOAP services, using Apache CXF. |
| [CXF-RS](../../components/next/cxfrs-component.md) | camel-cxf-rest-starter | Stable | 2.0 | Expose REST services described by JAX-RS resource classes, or send requests to REST services, using Apache CXF. |
| [CyberArk Vault](../../components/next/cyberark-vault-component.md) | camel-cyberark-vault-starter | Stable | 4.17 | Retrieve and store secrets in CyberArk Conjur. |
| [Dapr](../../components/next/dapr-component.md) | camel-dapr-starter | Stable | 4.12 | Invoke services, manage state, publish and subscribe to events, and use the bindings, secrets, configuration, locks and workflows of the Dapr building blocks through the Dapr sidecar. |
| [Data Format](../../components/next/dataformat-component.md) | camel-dataformat-starter | Stable | 2.12 | Marshal or unmarshal the message body with a Camel data format, such as JAXB, CSV or JSON. |
| [Dataset](../../components/next/dataset-component.md) | camel-dataset-starter | Stable | 1.3 | Send the messages of a DataSet for load and soak testing, and check that the messages received match the DataSet. |
| [DataSet Test](../../components/next/dataset-test-component.md) | camel-dataset-starter | Stable | 1.3 | Check that the messages received match the expected bodies, which are polled from another endpoint on startup. |
| [Debezium DB2 Connector](../../components/next/debezium-db2-component.md) | camel-debezium-db2-starter | Stable | 3.17 | Capture the row changes of tables in an IBM Db2 database with the Debezium Db2 connector. |
| [Debezium MongoDB Connector](../../components/next/debezium-mongodb-component.md) | camel-debezium-mongodb-starter | Stable | 3.0 | Capture the document changes of collections in a MongoDB replica set or sharded cluster with the Debezium MongoDB connector. |
| [Debezium MySQL Connector](../../components/next/debezium-mysql-component.md) | camel-debezium-mysql-starter | Stable | 3.0 | Capture the row changes of tables in a MySQL database with the Debezium MySQL connector. |
| [Debezium Oracle Connector](../../components/next/debezium-oracle-component.md) | camel-debezium-oracle-starter | Stable | 3.17 | Capture the row changes of tables in an Oracle database with the Debezium Oracle connector. |
| [Debezium PostgreSQL Connector](../../components/next/debezium-postgres-component.md) | camel-debezium-postgres-starter | Stable | 3.0 | Capture the row changes of tables in a PostgreSQL database with the Debezium PostgreSQL connector. |
| [Debezium SQL Server Connector](../../components/next/debezium-sqlserver-component.md) | camel-debezium-sqlserver-starter | Stable | 3.0 | Capture the row changes of tables in a SQL Server database with the Debezium SQL Server connector. |
| [Deep Java Library](../../components/next/djl-component.md) | camel-djl-starter | Stable | 3.3 | Run inference with a deep learning model on the message body using Deep Java Library (DJL). |
| [DFDL](../../components/next/dfdl-component.md) | camel-dfdl-starter | Stable | 4.11 | Transform fixed format data, such as EDI messages, to and from XML with a DFDL (Data Format Description Language) schema, using Apache Daffodil. |
| [DHIS2](../../components/next/dhis2-component.md) | camel-dhis2-starter | Stable | 4.0 | Get, create, update and delete DHIS2 resources and generate the DHIS2 analytics tables through the DHIS2 Web API. |
| [Direct](../../components/next/direct-component.md) | camel-direct-starter | Stable | 1.0 | Call another route in the same CamelContext synchronously. |
| [Disruptor](../../components/next/disruptor-component.md) | camel-disruptor-starter | Stable | 2.12 | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). |
| [Disruptor VM](../../components/next/disruptor-vm-component.md) | camel-disruptor-starter | Stable | 2.12 | Send and receive messages asynchronously between routes through an LMAX Disruptor ring buffer, within one CamelContext (disruptor) or between the CamelContexts of the JVM (disruptor-vm). |
| [DNS](../../components/next/dns-component.md) | camel-dns-starter | Stable | 2.7 | Query DNS records and resolve host names to IP addresses, using the dnsjava library. |
| [Docker](../../components/next/docker-component.md) | camel-docker-starter | Stable | 2.15 | Manage Docker containers, images and networks, and receive Docker events and container statistics. |
| [Docling](../../components/next/docling-component.md) | camel-docling-starter | Stable | 4.15 | Convert documents such as PDF, Word or HTML files to Markdown, HTML, JSON or text, extract their metadata or chunk them, with the docling CLI or a docling-serve server. |
| [Drill](../../components/next/drill-component.md) | camel-drill-starter | Stable | 2.19 | Perform queries against an Apache Drill cluster. |
| [Dropbox](../../components/next/dropbox-component.md) | camel-dropbox-starter | Stable | 2.14 | Upload, download, move, delete and search files and folders on Dropbox. |
| [DuckDB](../../components/next/duckdb-component.md) | camel-duckdb-starter | Stable | 4.22 | Execute SQL statements and queries, insert rows and bulk load files into DuckDB, the in-process analytical SQL database. |
| [Dynamic Router](../../components/next/dynamic-router-component.md) | camel-dynamic-router-starter | Stable | 3.15 | Route exchanges to the subscribers of a channel whose predicates match, where the subscriptions can change at runtime. |
| [Dynamic Router Control](../../components/next/dynamic-router-control-component.md) | camel-dynamic-router-starter | Stable | 4.4 | Add, update and remove the subscriptions of the channels of the Dynamic Router, and list them with their routing statistics. |
| [Ehcache](../../components/next/ehcache-component.md) | camel-ehcache-starter | Stable | 2.18 | Store, get and remove the entries of an Ehcache 3 cache, and receive the events of its entries. |
| [Elasticsearch](../../components/next/elasticsearch-component.md) | camel-elasticsearch-starter | Stable | 3.19 | Index, update, get, search and delete documents and indices in Elasticsearch with the Java API Client. |
| [Elasticsearch Low level Rest Client](../../components/next/elasticsearch-rest-client-component.md) | camel-elasticsearch-rest-client-starter | Stable | 4.3 | Index, get, delete and search documents, and create and delete indices, in Elasticsearch or OpenSearch with the Elasticsearch low-level REST client. |
| [Event](../../components/next/event-component.md) | camel-event-starter | Stable | 4.19 | Receive the internal events of the CamelContext, such as a route that started or an exchange that failed. |
| [Exec](../../components/next/exec-component.md) | camel-exec-starter | Stable | 2.3 | Execute commands on the underlying operating system. |
| [FHIR](../../components/next/fhir-component.md) | camel-fhir-starter | Stable | 2.23 | Create, read, update, delete and search healthcare resources on a FHIR (Fast Healthcare Interoperability Resources) server with the HAPI FHIR client. |
| [File](../../components/next/file-component.md) | camel-file-starter | Stable | 1.0 | Read and write files in a directory of the file system. |
| [File Watch](../../components/next/file-watch-component.md) | camel-file-watch-starter | Stable | 3.0 | Receive an event when a file or directory is created, modified or deleted in a directory of the file system. |
| [Flatpack](../../components/next/flatpack-component.md) | camel-flatpack-starter | Stable | 1.4 | Parse fixed-length and delimited files with the FlatPack library, and send the rows to the consumers of the same endpoint. |
| [Flink](../../components/next/flink-component.md) | camel-flink-starter | Stable | 2.18 | Run Apache Flink DataStream jobs, passing the message body to a callback that builds the job. |
| [Flowable](../../components/next/flowable-component.md) | camel-flowable-starter | Stable | 4.9 | Send events to and receive events from Flowable BPMN processes and CMMN cases through the channels of the Flowable Event Registry. |
| [FOP](../../components/next/fop-component.md) | camel-fop-starter | Stable | 2.10 | Render XSL-FO documents into PDF, PostScript, PNG and other output formats with Apache FOP. |
| [Freemarker](../../components/next/freemarker-component.md) | camel-freemarker-starter | Stable | 2.10 | Render a FreeMarker template with the data of the message and use the text it writes as the new message body. |
| [FTP](../../components/next/ftp-component.md) | camel-ftp-starter | Stable | 1.1 | Upload files to and download files from FTP servers. |
| [FTPS](../../components/next/ftps-component.md) | camel-ftp-starter | Stable | 2.2 | Upload files to and download files from FTP servers over TLS (FTPS). |
| [Geocoder](../../components/next/geocoder-component.md) | camel-geocoder-starter | Stable | 2.12 | Look up the latitude and longitude of an address, or the address of a latitude and longitude, with Google or a Nominatim server. |
| [Git](../../components/next/git-component.md) | camel-git-starter | Stable | 2.16 | Run git operations, such as clone, commit, push and pull, on a local repository with JGit, and receive its commits, branches and tags. |
| [GitHub2](../../components/next/github2-component.md) | camel-github2-starter | Stable | 4.18 | Poll a GitHub repository for new commits, pull requests, comments, tags and events, and comment on and close pull requests, set commit statuses, read files and create issues. |
| [Google BigQuery](../../components/next/google-bigquery-component.md) | camel-google-bigquery-starter | Stable | 2.20 | Insert rows into Google BigQuery tables. |
| [Google BigQuery Standard SQL](../../components/next/google-bigquery-sql-component.md) | camel-google-bigquery-starter | Stable | 2.23 | Run SQL queries and statements in Google BigQuery. |
| [Google Calendar](../../components/next/google-calendar-component.md) | camel-google-calendar-starter | Stable | 2.15 | Manage calendars, events and access control rules in Google Calendar through the Google Calendar API. |
| [Google Calendar Stream](../../components/next/google-calendar-stream-component.md) | camel-google-calendar-starter | Stable | 2.23 | Receive the events of a Google Calendar by polling the Google Calendar API. |
| [Google Cloud Functions](../../components/next/google-functions-component.md) | camel-google-functions-starter | Stable | 3.9 | Manage and call functions in Google Cloud Functions. |
| [Google Cloud Speech To Text](../../components/next/google-speech-to-text-component.md) | camel-google-speech-to-text-starter | Stable | 4.19 | Transcribe audio to text with the Google Cloud Speech-to-Text API. |
| [Google Cloud Text To Speech](../../components/next/google-text-to-speech-component.md) | camel-google-text-to-speech-starter | Stable | 4.19 | Synthesize speech audio from text and list the available voices with Google Cloud Text-to-Speech. |
| [Google Cloud Vision](../../components/next/google-vision-component.md) | camel-google-vision-starter | Stable | 4.19 | Detect labels, text, faces, logos, objects and more in images with the Google Cloud Vision API. |
| [Google Drive](../../components/next/google-drive-component.md) | camel-google-drive-starter | Stable | 2.14 | Manage files in Google Drive. |
| [Google Firestore](../../components/next/google-firestore-component.md) | camel-google-firestore-starter | Stable | 4.19 | Store, retrieve and query documents in Google Cloud Firestore collections. |
| [Google Mail](../../components/next/google-mail-component.md) | camel-google-mail-starter | Stable | 2.15 | Send, read and manage the messages, drafts, threads and labels of a Google Mail (Gmail) mailbox with the Gmail API. |
| [Google Mail Stream](../../components/next/google-mail-stream-component.md) | camel-google-mail-starter | Stable | 2.22 | Receive the mails of a Google Mail (Gmail) mailbox that match a search query, by polling the Gmail API. |
| [Google Pubsub](../../components/next/google-pubsub-component.md) | camel-google-pubsub-starter | Stable | 2.19 | Send messages to Google Cloud Pub/Sub topics and receive messages from Pub/Sub subscriptions. |
| [Google Secret Manager](../../components/next/google-secret-manager-component.md) | camel-google-secret-manager-starter | Stable | 3.16 | Create, access, list and delete secrets in Google Cloud Secret Manager. |
| [Google Sheets](../../components/next/google-sheets-component.md) | camel-google-sheets-starter | Stable | 2.23 | Manage spreadsheets in Google Sheets. |
| [Google Sheets Stream](../../components/next/google-sheets-stream-component.md) | camel-google-sheets-starter | Stable | 2.23 | Receive the values of ranges of a Google Sheets spreadsheet, or the whole spreadsheet, on every poll. |
| [Google Storage](../../components/next/google-storage-component.md) | camel-google-storage-starter | Stable | 3.9 | Store and retrieve objects from Google Cloud Storage Service using the google-cloud-storage library. |
| [Google Vertex AI](../../components/next/google-vertexai-component.md) | camel-google-vertexai-starter | Stable | 4.17 | Generate text, images and embeddings with Gemini, Imagen and partner models, such as Claude, on Google Cloud Vertex AI. |
| [GraphQL](../../components/next/graphql-component.md) | camel-graphql-starter | Stable | 3.0 | Send GraphQL queries and mutations and receive subscription events. |
| [gRPC](../../components/next/grpc-component.md) | camel-grpc-starter | Stable | 2.19 | Expose gRPC services and call remote gRPC services, with Protocol Buffers messages over HTTP/2. |
| [HashiCorp Vault](../../components/next/hashicorp-vault-component.md) | camel-hashicorp-vault-starter | Stable | 3.18 | Create, read, delete and list secrets in a KV version 2 secrets engine of HashiCorp Vault. |
| [Hazelcast Instance](../../components/next/hazelcast-instance-component.md) | camel-hazelcast-starter | Stable | 2.7 | Receive an event when a member joins or leaves a Hazelcast cluster. |
| [Hazelcast List](../../components/next/hazelcast-list-component.md) | camel-hazelcast-starter | Stable | 2.7 | Add, get and remove the items of a Hazelcast distributed list, and receive an event when an item is added or removed. |
| [Hazelcast Map](../../components/next/hazelcast-map-component.md) | camel-hazelcast-starter | Stable | 2.7 | Put, get, query and remove the entries of a Hazelcast distributed map, and receive an event when an entry changes. |
| [Hazelcast Multimap](../../components/next/hazelcast-multimap-component.md) | camel-hazelcast-starter | Stable | 2.7 | Put, get and remove the values of the keys of a Hazelcast distributed multimap, and receive an event when an entry changes. |
| [Hazelcast PN Counter](../../components/next/hazelcast-pncounter-component.md) | camel-hazelcast-starter | Stable | 4.19 | Increment, decrement and read a Hazelcast PN counter, a CRDT counter. |
| [Hazelcast Queue](../../components/next/hazelcast-queue-component.md) | camel-hazelcast-starter | Stable | 2.7 | Add, poll and remove the items of a Hazelcast distributed queue, and receive its items or an event when an item is added or removed. |
| [Hazelcast Replicated Map](../../components/next/hazelcast-replicatedmap-component.md) | camel-hazelcast-starter | Stable | 2.16 | Put, get and remove the entries of a Hazelcast replicated map, and receive an event when an entry changes. |
| [Hazelcast Ringbuffer](../../components/next/hazelcast-ringbuffer-component.md) | camel-hazelcast-starter | Stable | 2.16 | Add items to a Hazelcast ringbuffer, and read the item at its head or its tail. |
| [Hazelcast SEDA](../../components/next/hazelcast-seda-component.md) | camel-hazelcast-starter | Stable | 2.7 | Send and receive messages asynchronously between Camel routes, in the same or in different JVMs, through a Hazelcast queue. |
| [Hazelcast Set](../../components/next/hazelcast-set-component.md) | camel-hazelcast-starter | Stable | 2.7 | Add and remove the items of a Hazelcast distributed set, and receive an event when an item is added or removed. |
| [Hazelcast Topic](../../components/next/hazelcast-topic-component.md) | camel-hazelcast-starter | Stable | 2.15 | Publish messages to a Hazelcast topic, and receive the messages published to it. |
| [Hibernate](../../components/next/hibernate-component.md) | camel-hibernate-starter | Preview | 4.24 | Run HQL queries, look up, insert and upsert entities, and poll entities from a relational database with Hibernate ORM. |
| [HiveMQ](../../components/next/hivemq-component.md) | camel-hivemq-starter | Preview | 4.23 | Send messages to and receive messages from an MQTT broker with the HiveMQ MQTT Client. |
| [HTTP](../../components/next/http-component.md) | camel-http-starter | Stable | 2.3 | Send requests to external HTTP servers using Apache HTTP Client 5.x. |
| [Huawei Cloud Face Recognition Service (FRS)](../../components/next/hwcloud-frs-component.md) | camel-huaweicloud-frs-starter | Stable | 3.15 | Detect faces in images, compare the faces in two images and check the liveness of a person in a video with Huawei Cloud Face Recognition Service (FRS). |
| [Huawei Cloud Image Recognition](../../components/next/hwcloud-imagerecognition-component.md) | camel-huaweicloud-imagerecognition-starter | Stable | 3.12 | Recognize celebrities and tag the objects, scenes and concepts in images with Huawei Cloud Image Recognition. |
| [Huawei Distributed Message Service (DMS)](../../components/next/hwcloud-dms-component.md) | camel-huaweicloud-dms-starter | Stable | 3.12 | Create, update, query, list and delete Kafka and RabbitMQ instances of Huawei Cloud Distributed Message Service (DMS). |
| [Huawei FunctionGraph](../../components/next/hwcloud-functiongraph-component.md) | camel-huaweicloud-functiongraph-starter | Stable | 3.11 | Invoke serverless functions in Huawei Cloud FunctionGraph. |
| [Huawei Identity and Access Management (IAM)](../../components/next/hwcloud-iam-component.md) | camel-huaweicloud-iam-starter | Stable | 3.11 | List, read and update the users and user groups of Huawei Cloud Identity and Access Management (IAM). |
| [Huawei Object Storage Service (OBS)](../../components/next/hwcloud-obs-component.md) | camel-huaweicloud-obs-starter | Stable | 3.12 | Upload, download and list objects and manage buckets of Huawei Cloud Object Storage Service (OBS). |
| [Huawei Simple Message Notification (SMN)](../../components/next/hwcloud-smn-component.md) | camel-huaweicloud-smn-starter | Stable | 3.8 | Publish messages to topics of Huawei Cloud Simple Message Notification (SMN). |
| [Hugging Face](../../components/next/huggingface-component.md) | camel-huggingface-starter | Stable | 4.19 | Run Hugging Face models for tasks such as text classification, summarization, chat and speech recognition, in a Python process of Deep Java Library (DJL). |
| [IBM Cloud Object Storage](../../components/next/ibm-cos-component.md) | camel-ibm-cos-starter | Stable | 4.16 | Store and retrieve objects from IBM Cloud Object Storage. |
| [IBM Secrets Manager](../../components/next/ibm-secrets-manager-component.md) | camel-ibm-secrets-manager-starter | Stable | 4.11 | Create, get, update, list and delete secrets in IBM Cloud Secrets Manager. |
| [IBM Watson Discovery](../../components/next/ibm-watson-discovery-component.md) | camel-ibm-watson-discovery-starter | Stable | 4.16 | Search an IBM Watson Discovery project with natural language queries and manage its collections and documents. |
| [IBM Watson Language](../../components/next/ibm-watson-language-component.md) | camel-ibm-watson-language-starter | Stable-deprecated | 4.16 | Analyze text and web pages with IBM Watson Natural Language Understanding. |
| [IBM Watson Speech to Text](../../components/next/ibm-watson-speech-to-text-component.md) | camel-ibm-watson-speech-to-text-starter | Stable | 4.17 | Transcribe audio to text with IBM Watson Speech to Text, and list or get its speech models and custom language models. |
| [IBM Watson Text to Speech](../../components/next/ibm-watson-text-to-speech-component.md) | camel-ibm-watson-text-to-speech-starter | Stable | 4.17 | Synthesize speech from text with IBM Watson Text to Speech, and list or get its voices, custom models and the pronunciation of words. |
| [IBM watsonx.ai](../../components/next/ibm-watsonx-ai-component.md) | camel-ibm-watsonx-ai-starter | Stable | 4.18 | Generate text, chat, embed, rerank and tokenize text, extract and classify documents, detect harmful content and forecast time series with the foundation models and deployments of IBM watsonx.ai. |
| [IBM watsonx.data](../../components/next/ibm-watsonx-data-component.md) | camel-ibm-watsonx-data-starter | Stable | 4.19 | Manage the catalogs, schemas, tables, engines and storage registrations of an IBM watsonx.data lakehouse. |
| [Iggy](../../components/next/iggy-component.md) | camel-iggy-starter | Preview | 4.17 | Send messages to and receive messages from topics of the Apache Iggy message streaming platform. |
| [Ignite Cache](../../components/next/ignite-cache-component.md) | camel-ignite-starter | Stable | 2.17 | Perform cache operations on an Ignite cache or consume changes from a continuous query. |
| [Ignite Compute](../../components/next/ignite-compute-component.md) | camel-ignite-starter | Stable | 2.17 | Run compute operations on an Ignite cluster. |
| [Ignite Events](../../components/next/ignite-events-component.md) | camel-ignite-starter | Stable | 2.17 | Receive the events that the local Ignite node records, such as cache, task and discovery events. |
| [Ignite ID Generator](../../components/next/ignite-idgen-component.md) | camel-ignite-starter | Stable | 2.17 | Generate unique IDs from an Ignite atomic sequence that the nodes of the cluster share. |
| [Ignite Messaging](../../components/next/ignite-messaging-component.md) | camel-ignite-starter | Stable | 2.17 | Send and receive messages from an Ignite topic. |
| [Ignite Queues](../../components/next/ignite-queue-component.md) | camel-ignite-starter | Stable | 2.17 | Add, take and inspect the elements of a distributed Ignite queue. |
| [Ignite Sets](../../components/next/ignite-set-component.md) | camel-ignite-starter | Stable | 2.17 | Add, remove and inspect the elements of a distributed Ignite set. |
| [Infinispan](../../components/next/infinispan-component.md) | camel-infinispan-starter | Stable | 2.13 | Read and write the entries of caches on a remote Infinispan server with the Hot Rod client, and receive their events. |
| [Infinispan Embedded](../../components/next/infinispan-embedded-component.md) | camel-infinispan-embedded-starter | Stable | 2.13 | Read and write the entries of caches of an Infinispan cache manager embedded in the application, and receive their events. |
| [InfluxDB](../../components/next/influxdb-component.md) | camel-influxdb-starter | Stable | 2.18 | Write points to and run queries on InfluxDB v1, a time series database. |
| [InfluxDB2](../../components/next/influxdb2-component.md) | camel-influxdb2-starter | Stable | 3.20 | Write time series data to InfluxDB 2.x. |
| [JCache](../../components/next/jcache-component.md) | camel-jcache-starter | Stable | 2.17 | Put, get and remove the entries of a JSR-107 (JCache) cache, and receive its cache entry events. |
| [JCR](../../components/next/jcr-component.md) | camel-jcr-starter | Stable | 1.3 | Store and read nodes in a JCR (Java Content Repository) and receive its observation events. |
| [JDBC](../../components/next/jdbc-component.md) | camel-jdbc-starter | Stable | 1.2 | Execute the SQL statement of the message body on a database through a JDBC DataSource. |
| [Jetty](../../components/next/jetty-component.md) | camel-jetty-starter | Stable | 1.2 | Expose HTTP endpoints using Jetty 12. |
| [JGroups](../../components/next/jgroups-component.md) | camel-jgroups-starter | Stable | 2.13 | Exchange messages with JGroups clusters. |
| [JGroups raft](../../components/next/jgroups-raft-component.md) | camel-jgroups-raft-starter | Stable | 2.24 | Append data to the replicated log of a JGroups-raft cluster, and receive the leader and follower role changes of the local member. |
| [Jira](../../components/next/jira-component.md) | camel-jira-starter | Stable | 3.0 | Create, update and query issues in Atlassian Jira, and poll Jira for new issues, new comments and changed fields. |
| [JMS](../../components/next/jms-component.md) | camel-jms-starter | Stable | 1.0 | Send and receive messages to/from JMS message brokers. |
| [JMX](../../components/next/jmx-component.md) | camel-jmx-starter | Stable | 2.6 | Receive the notifications of an MBean on a local or remote MBean server, or of a JMX monitor that observes an MBean attribute. |
| [JOLT](../../components/next/jolt-component.md) | camel-jolt-starter | Stable | 2.16 | Transform JSON to JSON with a JOLT specification. |
| [JOOQ](../../components/next/jooq-component.md) | camel-jooq-starter | Stable | 3.0 | Store and consume jOOQ records in an SQL database, and run jOOQ or plain SQL queries. |
| [JPA](../../components/next/jpa-component.md) | camel-jpa-starter | Stable | 1.0 | Store and retrieve Java objects from databases using Java Persistence API (JPA). |
| [JSLT](../../components/next/jslt-component.md) | camel-jslt-starter | Stable | 3.1 | Query or transform JSON payloads using JSLT. |
| [JSON Schema Validator](../../components/next/json-validator-component.md) | camel-json-validator-starter | Stable | 2.20 | Validate the JSON in the message body or in a header against a JSON Schema, with the NetworkNT JSON Schema Validator. |
| [JSONata](../../components/next/jsonata-component.md) | camel-jsonata-starter | Stable | 3.5 | Transform JSON data with a JSONata expression. |
| [JT400](../../components/next/jt400-component.md) | camel-jt400-starter | Stable | 1.5 | Send and receive data queue entries and message queue messages, and call programs and service programs, on an IBM i system (formerly AS/400 and iSeries). |
| [JTE](../../components/next/jte-component.md) | camel-jte-starter | Stable | 4.4 | Transform messages using a Java based template engine (JTE). |
| [Kafka](../../components/next/kafka-component.md) | camel-kafka-starter | Stable | 2.13 | Send and receive messages to/from an Apache Kafka broker. |
| [Kafka Share](../../components/next/kafka-share-component.md) | camel-kafka-share-starter | Preview | 4.23 | Consume messages from Apache Kafka topics as a queue, using a share group. |
| [Kamelet](../../components/next/kamelet-component.md) | camel-kamelet-starter | Stable | 3.8 | Send messages to or consume messages from Kamelets, the route templates from which Camel creates a route for each use. |
| [Keycloak](../../components/next/keycloak-component.md) | camel-keycloak-starter | Stable | 4.15 | Manage the realms, users, roles, groups, clients and other resources of Keycloak with its Admin API, and receive Keycloak user and admin events. |
| [Knative](../../components/next/knative-component.md) | camel-knative-starter | Stable | 3.15 | Send events to and receive events from Knative brokers, channels and services as CloudEvents over HTTP. |
| [Knative Http](../../components/next/knative-http-component.md) | camel-knative-http-starter | Stable | 3.15 | Camel Knative HTTP |
| [KServe](../../components/next/kserve-component.md) | camel-kserve-starter | Stable | 4.10 | Send inference requests to an AI model server over the KServe Open Inference Protocol v2 gRPC API, and check the readiness, liveness and metadata of the server and its models. |
| [Kubernetes ConfigMap](../../components/next/kubernetes-config-maps-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes ConfigMaps and get notified on ConfigMap changes. |
| [Kubernetes Cronjob](../../components/next/kubernetes-cronjob-component.md) | camel-kubernetes-starter | Stable | 4.3 | Perform operations on Kubernetes CronJobs. |
| [Kubernetes Custom Resources](../../components/next/kubernetes-custom-resources-component.md) | camel-kubernetes-starter | Stable | 3.7 | Perform operations on Kubernetes Custom Resources and get notified on Custom Resource changes. |
| [Kubernetes Deployments](../../components/next/kubernetes-deployments-component.md) | camel-kubernetes-starter | Stable | 2.20 | Perform operations on Kubernetes Deployments and get notified on Deployment changes. |
| [Kubernetes Event](../../components/next/kubernetes-events-component.md) | camel-kubernetes-starter | Stable | 3.20 | Perform operations on Kubernetes Events and get notified on Event changes. |
| [Kubernetes HPA](../../components/next/kubernetes-hpa-component.md) | camel-kubernetes-starter | Stable | 2.23 | Perform operations on Kubernetes Horizontal Pod Autoscalers (HPA) and get notified on HPA changes. |
| [Kubernetes Job](../../components/next/kubernetes-job-component.md) | camel-kubernetes-starter | Stable | 2.23 | Perform operations on Kubernetes Jobs. |
| [Kubernetes Namespaces](../../components/next/kubernetes-namespaces-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Namespaces and get notified on Namespace changes. |
| [Kubernetes Nodes](../../components/next/kubernetes-nodes-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Nodes and get notified on Node changes. |
| [Kubernetes Persistent Volume](../../components/next/kubernetes-persistent-volumes-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Persistent Volumes. |
| [Kubernetes Persistent Volume Claim](../../components/next/kubernetes-persistent-volumes-claims-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Persistent Volume Claims. |
| [Kubernetes Pods](../../components/next/kubernetes-pods-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Pods and get notified on Pod changes. |
| [Kubernetes Replication Controller](../../components/next/kubernetes-replication-controllers-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Replication Controllers and get notified on Replication Controller changes. |
| [Kubernetes Resources Quota](../../components/next/kubernetes-resources-quota-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Resource Quotas. |
| [Kubernetes Secrets](../../components/next/kubernetes-secrets-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Secrets. |
| [Kubernetes Service Account](../../components/next/kubernetes-service-accounts-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Service Accounts. |
| [Kubernetes Services](../../components/next/kubernetes-services-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on Kubernetes Services and get notified on Service changes. |
| [Kudu](../../components/next/kudu-component.md) | camel-kudu-starter | Stable | 3.0 | Insert, update, upsert, delete and scan rows of Apache Kudu tables, and create tables. |
| [LangChain4j Agent](../../components/next/langchain4j-agent-component.md) | camel-langchain4j-agent-starter | Preview | 4.14 | Send a message to an AI agent of LangChain4j, which can call Camel routes and MCP servers as tools, and return its answer. |
| [LangChain4j Chat](../../components/next/langchain4j-chat-component.md) | camel-langchain4j-chat-starter | Stable | 4.5 | Send a message, a prompt template filled with variables, or a conversation to a chat model of LangChain4j and return its answer as text. |
| [LangChain4j Embedding Store](../../components/next/langchain4j-embeddingstore-component.md) | camel-langchain4j-embeddingstore-starter | Stable | 4.14 | Add, remove and search embeddings in a LangChain4j embedding store (a vector database). |
| [LangChain4j Embeddings](../../components/next/langchain4j-embeddings-component.md) | camel-langchain4j-embeddings-starter | Stable | 4.5 | Compute the embedding of a text, or of a List of texts, with an embedding model of LangChain4j, to store in a vector database or to search one by similarity. |
| [LangChain4j Ingest](../../components/next/langchain4j-ingest-component.md) | camel-langchain4j-ingest-starter | Preview | 4.23 | Ingest documents into a LangChain4j EmbeddingStore: the message body is split into text segments, or taken whole as media, embedded with an EmbeddingModel and stored. |
| [LangChain4j Web Search](../../components/next/langchain4j-web-search-component.md) | camel-langchain4j-web-search-starter | Stable | 4.8 | Search the web with a LangChain4j web search engine, such as Tavily or Google Custom Search. |
| [Language](../../components/next/language-component.md) | camel-language-starter | Stable | 2.5 | Execute scripts in any of the languages supported by Camel. |
| [LDAP](../../components/next/ldap-component.md) | camel-ldap-starter | Stable | 1.5 | Perform searches on LDAP servers. |
| [LDIF](../../components/next/ldif-component.md) | camel-ldif-starter | Stable | 2.20 | Apply the changes of an LDIF message body to an LDAP server. |
| [LLM Integration Guide](../../components/next/ai-llm-integration-guide.md) | undefined-starter |  |  |  |
| [Log Data](../../components/next/log-component.md) | camel-log-starter | Stable | 1.1 | Log the exchanges that pass through a route, or their throughput, with an SLF4J logger. |
| [Lucene](../../components/next/lucene-component.md) | camel-lucene-starter | Stable | 2.2 | Index messages into an Apache Lucene index and search the index with Lucene queries. |
| [Lumberjack](../../components/next/lumberjack-component.md) | camel-lumberjack-starter | Stable | 2.18 | Receive log events from Elastic Beats, such as Filebeat, and other clients of the Lumberjack protocol. |
| [Mail](../../components/next/mail-component.md) | camel-mail-starter | Stable | 1.0 | Send emails with SMTP and receive emails by polling a mailbox with IMAP or POP3. |
| [MapStruct](../../components/next/mapstruct-component.md) | camel-mapstruct-starter | Stable | 3.19 | Convert the message body to another Java type with the MapStruct mappers found on the classpath. |
| [Master](../../components/next/master-component.md) | camel-master-starter | Stable | 2.20 | Consume from an endpoint on only one node of a cluster at a time, with automatic failover to another node when that node loses the leadership. |
| [Metrics](../../components/next/metrics-component.md) | camel-metrics-starter | Stable | 2.14 | Update counters, gauges, histograms, meters and timers of a Dropwizard Metrics registry from Camel routes. |
| [Micrometer](../../components/next/micrometer-component.md) | camel-micrometer-starter | Stable | 2.22 | Collect various metrics directly from Camel routes using the Micrometer library. |
| [Microsoft Teams](../../components/next/microsoft-teams-component.md) | camel-microsoft-teams-starter | Preview | 4.25 | Receive the new messages of a Microsoft Teams channel and post messages to it. |
| [Milvus](../../components/next/milvus-component.md) | camel-milvus-starter | Stable | 4.5 | Create collections and indexes, and insert, upsert, delete, search and query entities in the Milvus vector database. |
| [Mina](../../components/next/mina-component.md) | camel-mina-starter | Stable | 2.10 | Send and receive data over TCP or UDP sockets, or over a pipe within the same JVM, with Apache MINA 2.x. |
| [MINA SFTP](../../components/next/mina-sftp-component.md) | camel-mina-sftp-starter | Stable | 4.18 | Upload and download files to/from SFTP servers using Apache MINA SSHD. |
| [Minio](../../components/next/minio-component.md) | camel-minio-starter | Stable-deprecated | 3.5 | Store and retrieve objects in MinIO or another Amazon S3 compatible object storage. |
| [MLLP](../../components/next/mllp-component.md) | camel-mllp-starter | Stable | 2.17 | Send and receive HL7 messages over TCP with the MLLP (Minimal Lower Layer Protocol) framing. |
| [Mock](../../components/next/mock-component.md) | camel-mock-starter | Stable | 1.0 | Test routes by recording the messages sent to the endpoint and checking them against expectations. |
| [MongoDB](../../components/next/mongodb-component.md) | camel-mongodb-starter | Stable | 2.19 | Insert, query, update and delete documents in MongoDB collections, and receive new documents or change events from a collection. |
| [MongoDB GridFS](../../components/next/mongodb-gridfs-component.md) | camel-mongodb-gridfs-starter | Stable | 2.18 | Store, read and remove files in a MongoDB GridFS bucket, and receive the files that are uploaded to it. |
| [MTConnect](../../components/next/mtconnect-component.md) | camel-mtconnect-starter | Preview | 4.24 | Receive the observations of an MTConnect agent through its streaming sample request or by polling it, one message per observation, or send the probe, current, sample and asset requests on demand. |
| [Mustache](../../components/next/mustache-component.md) | camel-mustache-starter | Stable | 2.12 | Render a Mustache template with the data of the message and use the text it writes as the new message body. |
| [MVEL](../../components/next/mvel-component.md) | camel-mvel-starter | Stable | 2.12 | Transform messages using an MVEL template. |
| [MyBatis](../../components/next/mybatis-component.md) | camel-mybatis-starter | Stable | 2.7 | Query, insert, update or delete rows in a relational database, or poll it for rows, with MyBatis mapped statements. |
| [MyBatis Bean](../../components/next/mybatis-bean-component.md) | camel-mybatis-starter | Stable | 2.22 | Call a method of a MyBatis mapper interface to query, insert, update or delete rows in a relational database. |
| [Nats](../../components/next/nats-component.md) | camel-nats-starter | Stable | 2.17 | Send and receive messages with the NATS messaging system, including JetStream streams. |
| [Neo4j](../../components/next/neo4j-component.md) | camel-neo4j-starter | Stable | 4.10 | Create, find and delete nodes in a Neo4j graph database, run Cypher queries, and store and search vector embeddings in a Neo4j vector index. |
| [Netty](../../components/next/netty-component.md) | camel-netty-starter | Stable | 2.14 | Send and receive data over TCP or UDP sockets with Netty 4.x. |
| [Netty HTTP](../../components/next/netty-http-component.md) | camel-netty-http-starter | Stable | 2.14 | Expose HTTP endpoints and send requests to HTTP servers, using Netty. |
| [OAI-PMH](../../components/next/oaipmh-component.md) | camel-oaipmh-starter | Stable | 3.5 | Harvest records and metadata from a repository with the OAI-PMH protocol. |
| [OData](../../components/next/odata-component.md) | camel-odata-starter | Preview | 4.23 | Read, create, update and delete the entities of an OData V4 service over HTTP, using JSON. |
| [Olingo2](../../components/next/olingo2-component.md) | camel-olingo2-starter | Stable-deprecated | 2.14 | Read and change the resources of an OData 2.0 service with Apache Olingo. |
| [Olingo4](../../components/next/olingo4-component.md) | camel-olingo4-starter | Stable-deprecated | 2.19 | Read, create, update and delete the resources of OData 4.0 services using the Apache Olingo client. |
| [Once](../../components/next/once-component.md) | camel-once-starter | Stable | 4.17 | Send a single message to the route once, after the route starts, which is useful for development and testing. |
| [OPA](../../components/next/opa-component.md) | camel-opa-starter | Preview | 4.23 | Evaluate an Open Policy Agent (OPA) policy decision for each message and set the allow or deny verdict in headers. |
| [OPC UA Browser](../../components/next/milo-browse-component.md) | camel-milo-starter | Stable | 3.15 | Browse the nodes of an OPC UA server and the references between them. |
| [OPC UA Client](../../components/next/milo-client-component.md) | camel-milo-starter | Stable | 2.19 | Read, write and monitor the values of nodes, and call methods, on an OPC UA server. |
| [OPC UA Server](../../components/next/milo-server-component.md) | camel-milo-starter | Stable | 2.19 | Expose values as variable nodes of an embedded OPC UA server, which OPC UA clients can read and write. |
| [OpenAI](../../components/next/openai-component.md) | camel-openai-starter | Stable | 4.17 | Send chat, Responses API, embeddings, audio, image, moderation and batch requests to OpenAI or an OpenAI-compatible server with the OpenAI Java SDK, and receive OpenAI webhook events. |
| [OpenFeature](../../components/next/openfeature-component.md) | camel-openfeature-starter | Preview | 4.23 | Evaluate feature flags through the OpenFeature API, with flagd or any other OpenFeature provider. |
| [OpenFGA](../../components/next/openfga-component.md) | camel-openfga-starter | Preview | 4.23 | Check authorization against an OpenFGA store, list and read its relationships, and write or delete relationship tuples. |
| [OpenSearch](../../components/next/opensearch-component.md) | camel-opensearch-starter | Stable | 4.0 | Index, update, get, search and delete documents and indices in OpenSearch with the OpenSearch Java client. |
| [OpenShift Build Config](../../components/next/openshift-build-configs-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on OpenShift Build Configs. |
| [OpenShift Builds](../../components/next/openshift-builds-component.md) | camel-kubernetes-starter | Stable | 2.17 | Perform operations on OpenShift Builds. |
| [OpenShift Deployment Configs](../../components/next/openshift-deploymentconfigs-component.md) | camel-kubernetes-starter | Stable | 3.18 | Perform operations on OpenShift Deployment Configs and get notified on Deployment Config changes. |
| [OpenStack Cinder](../../components/next/openstack-cinder-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Manage volumes and volume snapshots in OpenStack Cinder block storage. |
| [OpenStack Glance](../../components/next/openstack-glance-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Manage virtual machine images in OpenStack Glance. |
| [OpenStack Keystone](../../components/next/openstack-keystone-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Manage regions, domains, projects, users and groups in the OpenStack Keystone identity service. |
| [OpenStack Neutron](../../components/next/openstack-neutron-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Manage networks, subnets, ports and routers in OpenStack Neutron. |
| [OpenStack Nova](../../components/next/openstack-nova-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Manage servers, flavors and key pairs in OpenStack Nova compute. |
| [OpenStack Swift](../../components/next/openstack-swift-component.md) | camel-openstack-starter | Stable-deprecated | 2.19 | Store and retrieve objects and manage containers in OpenStack Swift object storage. |
| [OpenTelemetry Metrics](../../components/next/opentelemetry-metrics-component.md) | camel-opentelemetry-metrics-starter | Stable | 4.17 | Record OpenTelemetry metrics (counters, distribution summaries and timers) from Camel routes. |
| [OptaPlanner](../../components/next/optaplanner-component.md) | camel-optaplanner-starter | Stable | 2.13 | Solve planning problems with OptaPlanner. |
| [Paho](../../components/next/paho-component.md) | camel-paho-starter | Stable-deprecated | 2.16 | Send and receive messages to and from MQTT 3.1 and 3.1.1 brokers using the Eclipse Paho MQTT client. |
| [Paho MQTT 5](../../components/next/paho-mqtt5-component.md) | camel-paho-mqtt5-starter | Stable | 3.8 | Send and receive messages to and from MQTT 5 brokers using the Eclipse Paho MQTT v5 client. |
| [PDF](../../components/next/pdf-component.md) | camel-pdf-starter | Stable | 2.16 | Create PDF documents from text, append text to PDF documents, merge PDF files or extract the text of PDF documents. |
| [PGVector](../../components/next/pgvector-component.md) | camel-pgvector-starter | Stable | 4.19 | Store, delete and search vector embeddings in a PostgreSQL table with the pgvector extension. |
| [Pinecone](../../components/next/pinecone-component.md) | camel-pinecone-starter | Stable | 4.6 | Create and delete indexes and collections, and upsert, update, fetch, query and delete vectors in the Pinecone vector database. |
| [Platform HTTP](../../components/next/platform-http-component.md) | camel-platform-http-starter | Stable | 3.0 | Expose HTTP endpoints using the HTTP server available in the current platform. |
| [PLC4X](../../components/next/plc4x-component.md) | camel-plc4x-starter | Stable | 3.20 | Read tags from and write tags to Programmable Logic Controllers (PLC) with Apache PLC4X. |
| [PostgreSQL Event](../../components/next/pgevent-component.md) | camel-pgevent-starter | Stable | 2.15 | Send and receive notifications on a PostgreSQL channel with the LISTEN and NOTIFY commands. |
| [PostgreSQL Replication Slot](../../components/next/pg-replication-slot-component.md) | camel-pg-replication-slot-starter | Stable | 3.0 | Receive the changes of a PostgreSQL database from a logical replication slot. |
| [PQC Algorithms](../../components/next/pqc-component.md) | camel-pqc-starter | Stable | 4.12 | Sign and verify messages, encapsulate and extract secret keys, and manage keys with post-quantum cryptography (PQC) algorithms. |
| [Printer](../../components/next/lpr-component.md) | camel-printer-starter | Stable | 2.1 | Send documents as print jobs to local or network printers by using the Java Print Service API. |
| [Properties](../../components/next/properties-component.md) | camel-base-starter | Stable | 2.3 | The properties component is used for property placeholders in your Camel application, such as endpoint URIs. |
| [PubNub](../../components/next/pubnub-component.md) | camel-pubnub-starter | Stable | 2.19 | Send and receive messages over PubNub channels. |
| [Pulsar](../../components/next/pulsar-component.md) | camel-pulsar-starter | Stable | 2.24 | Send and receive messages to/from Apache Pulsar topics. |
| [Qdrant](../../components/next/qdrant-component.md) | camel-qdrant-starter | Stable | 4.5 | Create, inspect and delete collections, and upsert, retrieve, delete and search points in the Qdrant vector database. |
| [Quartz](../../components/next/quartz-component.md) | camel-quartz-starter | Stable | 2.12 | Generate messages on a schedule using the cron and simple triggers of the Quartz Scheduler. |
| [QuickFix](../../components/next/quickfix-component.md) | camel-quickfix-starter | Stable | 2.1 | Send and receive Financial Information eXchange (FIX) messages over the FIX sessions of an embedded QuickFIX/J engine. |
| [Reactive Streams](../../components/next/reactive-streams-component.md) | camel-reactive-streams-starter | Stable | 2.19 | Exchange messages with Reactive Streams Publishers and Subscribers, such as those of Reactor or RxJava, with backpressure. |
| [Ref](../../components/next/ref-component.md) | camel-ref-starter | Stable | 1.2 | Send messages to, or receive messages from, an endpoint that is looked up by name in the Camel registry. |
| [REST](../../components/next/rest-component.md) | camel-rest-starter | Stable | 2.14 | Expose REST services or call external REST services. |
| [REST API](../../components/next/rest-api-component.md) | camel-rest-starter | Stable | 2.16 | Expose the OpenAPI document of the REST services that are defined with the Rest DSL. |
| [REST OpenApi](../../components/next/rest-openapi-component.md) | camel-rest-openapi-starter | Stable | 3.1 | Call the operations of a REST API described by an OpenAPI 3.x specification, or serve the operations of a specification by routing each request to the route of its operationId. |
| [REST Postman](../../components/next/rest-postman-component.md) | camel-rest-postman-starter | Preview | 4.23 | Call the REST APIs described by a Postman Collection, or serve its requests as a contract-first REST service. |
| [Robot Framework](../../components/next/robotframework-component.md) | camel-robotframework-starter | Stable | 3.0 | Run Robot Framework test suites, passing the message body, headers and variables to the test cases as Robot Framework variables. |
| [RocketMQ](../../components/next/rocketmq-component.md) | camel-rocketmq-starter | Stable | 3.20 | Send messages to and receive messages from Apache RocketMQ topics. |
| [RSS](../../components/next/rss-component.md) | camel-rss-starter | Stable | 2.0 | Poll an RSS feed and receive its entries as ROME SyndFeed objects. |
| [Saga](../../components/next/saga-component.md) | camel-saga-starter | Stable | 2.21 | Complete or compensate the saga that an exchange takes part in through the Saga EIP. |
| [Salesforce](../../components/next/salesforce-component.md) | camel-salesforce-starter | Stable | 2.12 | Send requests to the Salesforce REST, Bulk and Apex APIs, publish events with the Pub/Sub API, and receive events from the Streaming and Pub/Sub APIs. |
| [SAP NetWeaver](../../components/next/sap-netweaver-component.md) | camel-sap-netweaver-starter | Stable | 2.12 | Send HTTP GET requests to SAP NetWeaver Gateway OData services. |
| [Scheduler](../../components/next/scheduler-component.md) | camel-scheduler-starter | Stable | 2.15 | Generate messages on a schedule, by default at a fixed delay using a java.util.concurrent.ScheduledExecutorService. |
| [Schematron](../../components/next/schematron-component.md) | camel-schematron-starter | Stable | 2.15 | Validate XML payloads against ISO Schematron rules and report the result in SVRL. |
| [SCP](../../components/next/scp-component.md) | camel-jsch-starter | Stable | 2.10 | Copy files to remote hosts using the secure copy protocol (SCP). |
| [SEDA](../../components/next/seda-component.md) | camel-seda-starter | Stable | 1.1 | Call another route in the same CamelContext asynchronously, through an in-memory queue. |
| [ServiceNow](../../components/next/servicenow-component.md) | camel-servicenow-starter | Stable | 2.18 | Query and change records, attachments, import sets and service catalog items of a ServiceNow instance through its REST API. |
| [Servlet](../../components/next/servlet-component.md) | camel-servlet-starter | Stable | 2.0 | Receive HTTP requests through a CamelHttpTransportServlet that runs in a Jakarta Servlet container, and reply to them. |
| [SFTP](../../components/next/sftp-component.md) | camel-ftp-starter | Stable | 1.1 | Upload files to and download files from SFTP servers (the SSH File Transfer Protocol). |
| [Shell](../../components/next/shell-component.md) | camel-shell-starter | Stable | 4.21 | Receive the lines a user types at an interactive terminal prompt and print the reply of the route to the terminal. |
| [Simple JMS](../../components/next/sjms-component.md) | camel-sjms-starter | Stable | 2.11 | Send messages to and receive messages from a JMS queue or topic using the plain JMS 1.1 API, without Spring JMS. |
| [Simple JMS2](../../components/next/sjms2-component.md) | camel-sjms2-starter | Stable | 2.19 | Send messages to and receive messages from a JMS queue or topic using the plain JMS 2.x API, without Spring JMS. |
| [Slack](../../components/next/slack-component.md) | camel-slack-starter | Stable | 2.16 | Send messages to a Slack channel or user, and receive the new messages of a Slack conversation. |
| [SMB](../../components/next/smb-component.md) | camel-smb-starter | Stable | 4.3 | Read and write files to Server Message Block (SMB) file shares. |
| [Smooks](../../components/next/smooks-component.md) | camel-smooks-starter | Stable | 4.7 | Transform, route and bind XML and non-XML data, such as EDI, CSV, JSON and YAML, with Smooks. |
| [SMPP](../../components/next/smpp-component.md) | camel-smpp-starter | Stable | 2.2 | Send and receive SMS messages through an SMSC (Short Message Service Center) with the SMPP protocol. |
| [SNMP](../../components/next/snmp-component.md) | camel-snmp-starter | Stable | 2.1 | Poll and walk SNMP (Simple Network Management Protocol) devices, and send and receive SNMP traps. |
| [Solr](../../components/next/solr-component.md) | camel-solr-starter | Stable | 4.8 | Index, search and delete documents in Apache Solr. |
| [SPIFFE](../../components/next/spiffe-component.md) | camel-spiffe-starter | Preview | 4.23 | Fetch and validate SPIFFE workload identity (X.509-SVID and JWT-SVID) from the SPIFFE Workload API. |
| [Splunk HEC](../../components/next/splunk-hec-component.md) | camel-splunk-hec-starter | Stable | 3.3 | Send events to Splunk using the HTTP Event Collector (HEC). |
| [Spring AI Chat](../../components/next/spring-ai-chat-component.md) | camel-spring-ai-chat-starter | Stable | 4.17 | Send prompts to a chat model through the Spring AI ChatClient and return the answer of the model. |
| [Spring AI Embeddings](../../components/next/spring-ai-embeddings-component.md) | camel-spring-ai-embeddings-starter | Stable | 4.17 | Compute embedding vectors of text with a Spring AI EmbeddingModel. |
| [Spring AI Image](../../components/next/spring-ai-image-component.md) | camel-spring-ai-image-starter | Stable | 4.19 | Generate images from a text prompt with a Spring AI ImageModel. |
| [Spring AI Vector Store](../../components/next/spring-ai-vector-store-component.md) | camel-spring-ai-vector-store-starter | Stable | 4.17 | Store, delete and search documents in a vector database with Spring AI. |
| [Spring Batch](../../components/next/spring-batch-component.md) | camel-spring-batch-starter | Stable | 2.10 | Launch Spring Batch jobs, with the message headers as the job parameters. |
| [Spring Event](../../components/next/spring-event-component.md) | camel-spring-starter | Stable | 1.4 | Publish and receive the Spring ApplicationEvents of the Spring ApplicationContext. |
| [Spring JDBC](../../components/next/spring-jdbc-component.md) | camel-spring-jdbc-starter | Stable | 3.10 | Execute the SQL statement of the message body on a database through a JDBC DataSource, using the connection of the current Spring transaction when there is one. |
| [Spring LDAP](../../components/next/spring-ldap-component.md) | camel-spring-ldap-starter | Stable | 2.11 | Search, add, modify and delete entries of an LDAP directory, and authenticate users against it, through a Spring LDAP LdapTemplate. |
| [Spring RabbitMQ](../../components/next/spring-rabbitmq-component.md) | camel-spring-rabbitmq-starter | Stable | 3.8 | Send and receive messages from RabbitMQ using Spring AMQP. |
| [Spring Redis](../../components/next/spring-redis-component.md) | camel-spring-redis-starter | Stable | 2.11 | Send commands to Redis and receive the messages of Redis Pub/Sub channels, using Spring Data Redis. |
| [Spring WebService](../../components/next/spring-ws-component.md) | camel-spring-ws-starter | Stable | 2.6 | Expose SOAP services, or send requests to SOAP services, using Spring Web Services. |
| [SQL](../../components/next/sql-component.md) | camel-sql-starter | Stable | 1.4 | Perform SQL queries using Spring JDBC. |
| [SQL Stored Procedure](../../components/next/sql-stored-component.md) | camel-sql-starter | Stable | 2.17 | Perform SQL queries as a JDBC Stored Procedures using Spring JDBC. |
| [SSH](../../components/next/ssh-component.md) | camel-ssh-starter | Stable | 2.10 | Execute commands on remote hosts using SSH. |
| [State Store](../../components/next/state-store-component.md) | camel-state-store-starter | Preview | 4.23 | Store, get and delete key-value entries in a pluggable KeyValueRepository, such as an in-memory store or a shared cache. |
| [StAX](../../components/next/stax-component.md) | camel-stax-starter | Stable | 2.9 | Parse XML payloads with a StAX reader and send the parse events to a SAX ContentHandler. |
| [Stitch](../../components/next/stitch-component.md) | camel-stitch-starter | Stable | 3.8 | Send batches of records to the Stitch Import API, which loads them into a table of the destination data warehouse. |
| [Stream](../../components/next/stream-component.md) | camel-stream-starter | Stable | 1.3 | Read from System.in, a file or an HTTP URL, and write to System.out, System.err, a file or an output stream in a message header. |
| [String Template](../../components/next/string-template-component.md) | camel-stringtemplate-starter | Stable | 1.2 | Render a StringTemplate (ST4) template with the data of the message and use the text it writes as the new message body. |
| [Stripe](../../components/next/stripe-component.md) | camel-stripe-starter | Preview | 4.17 | Create, retrieve, update, delete and list Stripe objects, such as customers, payment intents and subscriptions. |
| [Stub](../../components/next/stub-component.md) | camel-stub-starter | Stable | 2.10 | Replace any endpoint with an in-memory queue while developing or testing, by adding stub: in front of its URI. |
| [Tahu Edge Node / Device](../../components/next/tahu-edge-component.md) | camel-tahu-starter | Stable | 4.8 | Publish the Sparkplug B messages of Edge Nodes and Devices to MQTT servers using Eclipse Tahu. |
| [Tahu Host Application](../../components/next/tahu-host-component.md) | camel-tahu-starter | Stable | 4.8 | Receive Sparkplug B messages and metrics from MQTT servers as a Host Application using Eclipse Tahu. |
| [Telegram](../../components/next/telegram-component.md) | camel-telegram-starter | Stable | 2.18 | Send and receive messages using the Telegram Bot API. |
| [TensorFlow Serving](../../components/next/tensorflow-serving-component.md) | camel-tensorflow-serving-starter | Stable | 4.10 | Run inference on the models of a TensorFlow Serving model server over gRPC, and get their status and metadata. |
| [Thrift](../../components/next/thrift-component.md) | camel-thrift-starter | Stable | 2.20 | Call and expose remote procedures (RPC) of Apache Thrift services. |
| [Thymeleaf](../../components/next/thymeleaf-component.md) | camel-thymeleaf-starter | Stable | 4.1 | Transform messages using a Thymeleaf template. |
| [Tika](../../components/next/tika-component.md) | camel-tika-starter | Stable | 2.19 | Detect the media type of documents, or parse them to extract their content and metadata, using Apache Tika. |
| [Timer](../../components/next/timer-component.md) | camel-timer-starter | Stable | 1.0 | Generate messages in specified intervals using java.util.Timer. |
| [Twilio](../../components/next/twilio-component.md) | camel-twilio-starter | Stable | 2.20 | Send SMS and MMS messages, make phone calls and manage the resources of a Twilio account, such as phone numbers, recordings and SIP domains, with the Twilio REST API. |
| [Twitter Direct Message](../../components/next/twitter-directmessage-component.md) | camel-twitter-starter | Stable-deprecated | 2.10 | Send and receive Twitter direct messages. |
| [Twitter Search](../../components/next/twitter-search-component.md) | camel-twitter-starter | Stable-deprecated | 2.10 | Search for tweets with the Twitter search API. |
| [Twitter Timeline](../../components/next/twitter-timeline-component.md) | camel-twitter-starter | Stable-deprecated | 2.10 | Post tweets and receive the tweets of a home, mentions, user or list timeline. |
| [TypeSafe AI](../../components/next/typesafe-ai-component.md) | camel-typesafe-ai-starter | Preview | 4.23 | Ask the TypeSafe AI decision API yes/no, choice and score questions about text or JSON data. |
| [Undertow](../../components/next/undertow-component.md) | camel-undertow-starter | Stable | 2.16 | Expose HTTP and WebSocket endpoints, and send requests to HTTP servers or messages to the connected WebSocket peers. |
| [Validator](../../components/next/validator-component.md) | camel-validator-starter | Stable | 1.1 | Validate the XML message body, or a header, against an XML schema with the JAXP Validation API. |
| [Velocity](../../components/next/velocity-component.md) | camel-velocity-starter | Stable | 1.2 | Render a Velocity template with the data of the message and use the text it writes as the new message body. |
| [Vert.x](../../components/next/vertx-component.md) | camel-vertx-starter | Stable | 2.12 | Send and receive messages to and from an address on the Vert.x event bus. |
| [Vert.x HTTP Client](../../components/next/vertx-http-component.md) | camel-vertx-http-starter | Stable | 3.5 | Send requests to external HTTP servers using Vert.x |
| [Vert.x MQTT](../../components/next/vertx-mqtt-component.md) | camel-vertx-mqtt-starter | Preview | 4.24 | Send and receive messages with an MQTT 3.1.1 or MQTT 5 broker, using the Vert.x MQTT client. |
| [Vert.x WebSocket](../../components/next/vertx-websocket-component.md) | camel-vertx-websocket-starter | Stable | 3.5 | Receive and send WebSocket messages with Vert.x, as a WebSocket server or as a client of a remote WebSocket server. |
| [Wasm](../../components/next/wasm-component.md) | camel-wasm-starter | Experimental | 4.4 | Run Wasm programs (WASI Preview 1 command modules) with the message body as standard input. |
| [Weather](../../components/next/weather-component.md) | camel-weather-starter | Stable | 2.12 | Query the current weather and weather forecasts from OpenWeatherMap. |
| [Weaviate](../../components/next/weaviate-component.md) | camel-weaviate-starter | Stable | 4.12 | Create and delete collections, and create, update, delete, fetch, search and count objects in a Weaviate vector database. |
| [Web3j Ethereum Blockchain](../../components/next/web3j-component.md) | camel-web3j-starter | Stable | 2.22 | Call the JSON-RPC API of an Ethereum node with web3j, and receive new blocks, transactions and logs from it. |
| [Webhook](../../components/next/webhook-component.md) | camel-webhook-starter | Stable | 3.0 | Receive the push notifications of a webhook provider over HTTP for a Camel component that supports webhooks. |
| [WhatsApp](../../components/next/whatsapp-component.md) | camel-whatsapp-starter | Stable | 3.19 | Send messages to WhatsApp, and receive its events in webhook mode. |
| [WordPress](../../components/next/wordpress-component.md) | camel-wordpress-starter | Stable | 2.21 | Read, create, update and delete the posts and users of a WordPress site with the WordPress REST API. |
| [Workday](../../components/next/workday-component.md) | camel-workday-starter | Stable | 3.1 | Read custom reports through Workday Report-as-a-Service (RaaS) and resources of the Workday REST API. |
| [XChange](../../components/next/xchange-component.md) | camel-xchange-starter | Stable | 2.21 | Query the market data, the currency metadata and the account data of cryptocurrency exchanges with XChange. |
| [XJ](../../components/next/xj-component.md) | camel-xj-starter | Stable | 3.0 | Transform JSON to XML and XML to JSON with an XSLT stylesheet. |
| [XML Security Sign](../../components/next/xmlsecurity-sign-component.md) | camel-xmlsecurity-starter | Stable | 2.12 | Sign an XML document or plain text with an enveloped, enveloping or detached XML signature. |
| [XML Security Verify](../../components/next/xmlsecurity-verify-component.md) | camel-xmlsecurity-starter | Stable | 2.12 | Verify the XML signatures of an XML document and return the signed content. |
| [XMPP](../../components/next/xmpp-component.md) | camel-xmpp-starter | Stable | 1.0 | Send and receive XMPP (Jabber) messages, in private chats and in multi-user chat rooms. |
| [XQuery](../../components/next/xquery-component.md) | camel-saxon-starter | Stable | 1.0 | Query and/or transform XML payloads using XQuery and Saxon. |
| [XSLT](../../components/next/xslt-component.md) | camel-xslt-starter | Stable | 1.3 | Transform XML messages with an XSLT stylesheet. |
| [XSLT Saxon](../../components/next/xslt-saxon-component.md) | camel-xslt-saxon-starter | Stable | 3.0 | Transform XML messages with an XSLT stylesheet using Saxon, which supports XSLT 3.0. |
| [Zendesk](../../components/next/zendesk-component.md) | camel-zendesk-starter | Stable | 2.19 | Manage tickets, users, organizations and other resources of Zendesk Support through the Zendesk REST API. |
| [ZooKeeper](../../components/next/zookeeper-component.md) | camel-zookeeper-starter | Stable | 2.9 | Read, write, delete and watch the znodes of an Apache ZooKeeper cluster. |
| [ZooKeeper Master](../../components/next/zookeeper-master-component.md) | camel-zookeeper-master-starter | Stable | 2.19 | Run the consumer of an endpoint on only one node of a cluster, the master elected with ZooKeeper, with failover to another node when the master goes away. |

## Camel Data Formats

Number of Camel data formats: 0 in 0 JAR artifacts (0 deprecated)

    
| Data Format | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |

### Non-Spring-Boot Data Formats

    
| Data Format | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [ASN.1 File](../../components/next/dataformats/asn1-dataformat.md) | camel-asn1-starter | Stable | 2.20 | Encode and decode data structures using Abstract Syntax Notation One (ASN.1) |
| [Avro](../../components/next/dataformats/avro-dataformat.md) | camel-avro-starter | Stable | 2.14 | Serialize and deserialize messages using Apache Avro binary data format |
| [Avro Jackson 2](../../components/next/dataformats/avroJackson2-dataformat.md) | camel-jackson-avro-starter | Stable | 3.10 | Marshal POJOs to Avro and back using Jackson. |
| [Avro Jackson 3](../../components/next/dataformats/avroJackson3-dataformat.md) | camel-jackson3-avro-starter | Stable | 4.19 | Marshal POJOs to Avro and back using Jackson. |
| [Barcode](../../components/next/dataformats/barcode-dataformat.md) | camel-barcode-starter | Stable | 2.14 | Transform strings to various 1D/2D barcode bitmap formats and back |
| [Base64](../../components/next/dataformats/base64-dataformat.md) | camel-base64-starter | Stable | 2.11 | Encode and decode data using Base64 |
| [BeanIO](../../components/next/dataformats/beanio-dataformat.md) | camel-beanio-starter | Stable | 2.10 | Marshal and unmarshal Java beans to and from flat files (such as CSV, delimited, or fixed length formats) |
| [Bindy](../../components/next/dataformats/bindy-dataformat.md) | camel-bindy-starter | Stable | 2.0 | Marshal and unmarshal between POJOs and key-value pair (KVP) format using Camel Bindy |
| [CBOR](../../components/next/dataformats/cbor-dataformat.md) | camel-cbor-starter | Stable | 3.0 | Unmarshal a CBOR payload to POJO and back |
| [Crypto (Java Cryptographic Extension)](../../components/next/dataformats/crypto-dataformat.md) | camel-crypto-starter | Stable | 2.3 | Encrypt and decrypt messages using Java Cryptography Extension (JCE) |
| [CSV](../../components/next/dataformats/csv-dataformat.md) | camel-csv-starter | Stable | 1.3 | Handle CSV (Comma Separated Values) payloads |
| [DFDL](../../components/next/dataformats/dfdl-dataformat.md) | camel-dfdl-starter | Stable | 4.11 | Transforms fixed format data such as EDI message from/to XML using a Data Format Description Language (DFDL) |
| [FHIR JSon](../../components/next/dataformats/fhirJson-dataformat.md) | camel-fhir-starter | Stable | 2.21 | Marshall and unmarshall FHIR objects to/from JSON |
| [FHIR XML](../../components/next/dataformats/fhirXml-dataformat.md) | camel-fhir-starter | Stable | 2.21 | Marshall and unmarshall FHIR objects to/from XML |
| [Flatpack](../../components/next/dataformats/flatpack-dataformat.md) | camel-flatpack-starter | Stable | 2.1 | Marshal and unmarshal Java lists and maps to/from flat files (such as CSV, delimited, or fixed length formats) using Flatpack library |
| [Fory](../../components/next/dataformats/fory-dataformat.md) | camel-fory-starter | Stable | 4.9 | Serialize and deserialize messages using Apache Fory |
| [Grok](../../components/next/dataformats/grok-dataformat.md) | camel-grok-starter | Stable | 3.0 | Unmarshal unstructured data to objects using Logstash based Grok patterns |
| [Groovy JSon](../../components/next/dataformats/groovyJson-dataformat.md) | camel-groovy-starter | Stable | 4.19 | Transform between JSon and java.util.Map or java.util.List objects |
| [Groovy XML](../../components/next/dataformats/groovyXml-dataformat.md) | camel-groovy-starter | Stable | 4.15 | Transform between XML and Groovy Node (Map structure) objects |
| [GZip Deflater](../../components/next/dataformats/gzipDeflater-dataformat.md) | camel-zip-deflater-starter | Stable | 2.0 | Compress and decompress messages using java.util.zip.GZIP\*Stream |
| [HL7](../../components/next/dataformats/hl7-dataformat.md) | camel-hl7-starter | Stable | 2.0 | Marshal and unmarshal HL7 (Health Care) model objects using the HL7 MLLP codec |
| [iCal](../../components/next/dataformats/ical-dataformat.md) | camel-ical-starter | Stable | 2.12 | Marshal and unmarshal iCal (\*.ics) documents to/from model objects |
| [ISO-8583](../../components/next/dataformats/iso8583-dataformat.md) | camel-iso8583-starter | Stable | 4.14 | Create, edit and read ISO-8583 messages |
| [Jackson XML 2](../../components/next/dataformats/jacksonXml2-dataformat.md) | camel-jacksonxml-starter | Stable | 2.16 | Unmarshal an XML payloads to POJOs and back using XMLMapper extension of Jackson |
| [Jackson XML 3](../../components/next/dataformats/jacksonXml3-dataformat.md) | camel-jackson3xml-starter | Stable | 4.19 | Unmarshal an XML payloads to POJOs and back using XMLMapper extension of Jackson |
| [JAXB](../../components/next/dataformats/jaxb-dataformat.md) | camel-jaxb-starter | Stable | 1.0 | Unmarshal XML payloads to POJOs and back using JAXB2 XML marshalling standard |
| [JSON Fastjson](../../components/next/dataformats/fastjson-dataformat.md) | camel-fastjson-starter | Stable | 2.20 | Marshal POJOs to JSON and back using Fastjson |
| [JSON Gson](../../components/next/dataformats/gson-dataformat.md) | camel-gson-starter | Stable | 2.10 | Marshal POJOs to JSON and back using Gson |
| [JSON Jackson 2](../../components/next/dataformats/jackson2-dataformat.md) | camel-jackson-starter | Stable | 2.0 | Marshal POJOs to JSON and back using Jackson. |
| [JSON Jackson 3](../../components/next/dataformats/jackson3-dataformat.md) | camel-jackson3-starter | Stable | 4.19 | Marshal POJOs to JSON and back using Jackson. |
| [JSON JSON-B](../../components/next/dataformats/jsonb-dataformat.md) | camel-jsonb-starter | Stable | 3.7 | Marshal POJOs to JSON and back using JSON-B. |
| [JSonApi](../../components/next/dataformats/jsonApi-dataformat.md) | camel-jsonapi-starter | Stable | 3.0 | Marshal and unmarshal JSON:API resources using JSONAPI-Converter library |
| [LZF Deflate Compression](../../components/next/dataformats/lzf-dataformat.md) | camel-lzf-starter | Stable | 2.17 | Compress and decompress streams using LZF deflate algorithm |
| [MIME Multipart](../../components/next/dataformats/mimeMultipart-dataformat.md) | camel-mail-starter | Stable | 2.17 | Marshal Camel messages with attachments into MIME-Multipart messages and back |
| [OCSF](../../components/next/dataformats/ocsf-dataformat.md) | camel-ocsf-starter | Stable | 4.18 | Marshal and unmarshal OCSF (Open Cybersecurity Schema Framework) security events to/from JSON |
| [Parquet File](../../components/next/dataformats/parquetAvro-dataformat.md) | camel-parquet-avro-starter | Stable | 4.0 | Parquet Avro serialization and de-serialization |
| [PGP (Pretty Good Privacy Cryptographic)](../../components/next/dataformats/pgp-dataformat.md) | camel-crypto-pgp-starter | Stable | 2.9 | Encrypt and decrypt messages using Java Cryptographic Extension (JCE) and PGP |
| [PQC (Post-Quantum Cryptography)](../../components/next/dataformats/pqc-dataformat.md) | camel-pqc-starter | Stable | 4.16 | Encrypt and decrypt messages using Post-Quantum Cryptography Key Encapsulation Mechanisms (KEM) |
| [Protobuf](../../components/next/dataformats/protobuf-dataformat.md) | camel-protobuf-starter | Stable | 2.2 | Serialize and deserialize Java objects using Google’s Protocol buffers |
| [Protobuf Jackson 2](../../components/next/dataformats/protobufJackson2-dataformat.md) | camel-jackson-protobuf-starter | Stable | 3.10 | Marshal POJOs to Protobuf and back using Jackson. |
| [Protobuf Jackson 3](../../components/next/dataformats/protobufJackson3-dataformat.md) | camel-jackson3-protobuf-starter | Stable | 4.19 | Marshal POJOs to Protobuf and back using Jackson. |
| [RSS](../../components/next/dataformats/rss-dataformat.md) | camel-rss-starter | Stable | 2.1 | Transform from ROME SyndFeed Java Objects to XML and vice-versa |
| [Smooks](../../components/next/dataformats/smooks-dataformat.md) | camel-smooks-starter | Stable | 4.9 | Transform and bind XML as well as non-XML data, including EDI, CSV, JSON, and YAML using Smooks |
| [SOAP](../../components/next/dataformats/soap-dataformat.md) | camel-soap-starter | Stable | 2.3 | Marshal Java objects to SOAP messages and back |
| [SWIFT MT](../../components/next/dataformats/swiftMt-dataformat.md) | camel-swift-starter | Stable | 3.20 | Encode and decode SWIFT MT messages |
| [SWIFT MX](../../components/next/dataformats/swiftMx-dataformat.md) | camel-swift-starter | Stable | 3.20 | Encode and decode SWIFT MX messages |
| [Syslog](../../components/next/dataformats/syslog-dataformat.md) | camel-syslog-starter | Stable | 2.6 | Marshall SyslogMessages to RFC3164 and RFC5424 messages and back |
| [Tar File](../../components/next/dataformats/tarFile-dataformat.md) | camel-tarfile-starter | Stable | 2.16 | Archive files into tarballs or extract files from tarballs |
| [Thrift](../../components/next/dataformats/thrift-dataformat.md) | camel-thrift-starter | Stable | 2.20 | Serialize and deserialize messages using Apache Thrift binary data format |
| [TOON](../../components/next/dataformats/toon-dataformat.md) | camel-toon-starter | Preview | 4.23 | Marshal JSON-compatible Java values to TOON (Token-Oriented Object Notation) and unmarshal TOON back to Java objects. |
| [UBL](../../components/next/dataformats/ubl-dataformat.md) | camel-ubl-starter | Preview | 4.23 | Marshal and unmarshal UBL 2.1 (Universal Business Language) documents. |
| [uniVocity CSV](../../components/next/dataformats/univocityCsv-dataformat.md) | camel-univocity-parsers-starter | Stable | 2.15 | Marshal and unmarshal Java objects from and to CSV (Comma Separated Values) using UniVocity Parsers |
| [uniVocity Fixed Length](../../components/next/dataformats/univocityFixed-dataformat.md) | camel-univocity-parsers-starter | Stable | 2.15 | Marshal and unmarshal Java objects from and to fixed length records using UniVocity Parsers |
| [uniVocity TSV](../../components/next/dataformats/univocityTsv-dataformat.md) | camel-univocity-parsers-starter | Stable | 2.15 | Marshal and unmarshal Java objects from and to TSV (Tab-Separated Values) records using UniVocity Parsers |
| [XML Security](../../components/next/dataformats/xmlSecurity-dataformat.md) | camel-xmlsecurity-starter | Stable | 2.0 | Encrypt and decrypt XML payloads using Apache Santuario |
| [XSD JSON](../../components/next/dataformats/xsdJson-dataformat.md) | camel-xsd-json-starter | Preview | 4.24 | Unmarshal XML to JSON and marshal JSON to XML, driven by an XML Schema (an XSD, or the types of a WSDL), which gives the types, arrays, order and namespaces. |
| [YAML SnakeYAML](../../components/next/dataformats/snakeYaml-dataformat.md) | camel-snakeyaml-starter | Stable | 2.17 | Marshal and unmarshal Java objects to and from YAML using SnakeYAML |
| [Zip Deflater](../../components/next/dataformats/zipDeflater-dataformat.md) | camel-zip-deflater-starter | Stable | 2.12 | Compress and decompress streams using java.util.zip.Deflater and java.util.zip.Inflater |
| [Zip File](../../components/next/dataformats/zipFile-dataformat.md) | camel-zipfile-starter | Stable | 2.11 | Compression and decompress streams using java.util.zip.Zip\*Stream |

## Camel Languages

Number of Camel languages: 0 in 0 JAR artifacts (0 deprecated)

    
| Language | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |

### Non-Spring-Boot Languages

    
| Language | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [Bean Method](../../components/next/languages/bean-language.md) | camel-bean-starter | Stable | 1.3 | Calls a Java bean method |
| [Constant](../../components/next/languages/constant-language.md) | camel-core-languages-starter | Stable | 1.5 | A fixed value set only once during the route startup |
| [DataSonnet](../../components/next/languages/datasonnet-language.md) | camel-datasonnet-starter | Stable | 3.7 | To use DataSonnet scripts for message transformations |
| [ExchangeProperty](../../components/next/languages/exchangeProperty-language.md) | camel-core-languages-starter | Stable | 2.0 | Gets a property from the Exchange |
| [File](../../components/next/languages/file-language.md) | camel-core-languages-starter | Stable | 1.1 | File related capabilities for the Simple language |
| [Groovy](../../components/next/languages/groovy-language.md) | camel-groovy-starter | Stable | 1.3 | Evaluates a Groovy script |
| [Header](../../components/next/languages/header-language.md) | camel-core-languages-starter | Stable | 1.5 | Gets a header from the Exchange |
| [HL7 Terser](../../components/next/languages/hl7terser-language.md) | camel-hl7-starter | Stable | 2.11 | Get the value of a HL7 message field specified by terse location specification syntax |
| [Jactl](../../components/next/languages/jactl-language.md) | camel-jactl-starter | Stable | 4.22 | Evaluates a Jactl script |
| [Java](../../components/next/languages/java-language.md) | camel-joor-starter | Stable | 4.3 | Evaluates a Java (Java compiled once at runtime) expression |
| [JavaScript](../../components/next/languages/js-language.md) | camel-javascript-starter | Stable | 3.20 | Evaluates a JavaScript expression |
| [JQ](../../components/next/languages/jq-language.md) | camel-jq-starter | Stable | 3.18 | Evaluates a JQ expression against a JSON message body |
| [JSONPath](../../components/next/languages/jsonpath-language.md) | camel-jsonpath-starter | Stable | 2.13 | Evaluates a JSONPath expression against a JSON message body |
| [MVEL](../../components/next/languages/mvel-language.md) | camel-mvel-starter | Stable | 2.0 | Evaluates a MVEL template |
| [OpenFeature](../../components/next/languages/openfeature-language.md) | camel-openfeature-starter | Preview | 4.23 | Evaluate a feature flag as a boolean predicate |
| [Python](../../components/next/languages/python-language.md) | camel-python-starter | Experimental | 3.19 | Evaluates a Python expression |
| [Python 3](../../components/next/languages/python3-language.md) | camel-python3-starter | Preview | 4.23 | Evaluates a Python 3 expression |
| [QuickJS](../../components/next/languages/quickjs-language.md) | camel-quickjs-starter | Preview | 4.23 | Evaluates a JavaScript expression using QuickJS4J |
| [Ref](../../components/next/languages/ref-language.md) | camel-core-languages-starter | Stable | 2.8 | Uses an existing expression from the registry |
| [Semantic Evaluation](../../components/next/languages/semantic-language.md) | camel-semantic-starter | Preview | 4.23 | Invoke named evaluations of message content to produce boolean decisions, categories, scores and label sets through provider adapters |
| [Simple](../../components/next/languages/simple-language.md) | camel-core-languages-starter | Stable | 1.1 | Evaluates a Camel simple expression |
| [Simple - Advanced Features](../../components/next/languages/simple-advanced.md) | undefined-starter |  |  |  |
| [Simple - Built-in Functions](../../components/next/languages/simple-functions.md) | undefined-starter |  |  |  |
| [Simple - Built-in Operators](../../components/next/languages/simple-operators.md) | undefined-starter |  |  |  |
| [Simple - OGNL Expressions](../../components/next/languages/simple-ognl.md) | undefined-starter |  |  |  |
| [SpEL](../../components/next/languages/spel-language.md) | camel-spring-starter | Stable | 2.7 | Evaluates a Spring expression (SpEL) |
| [Tokenize](../../components/next/languages/tokenize-language.md) | camel-core-languages-starter | Stable | 2.0 | Tokenize text payloads using delimiter patterns |
| [TypeSafe AI](../../components/next/languages/typesafe-ai-language.md) | camel-typesafe-ai-starter | Preview | 4.23 | Evaluate a Noul question with the TypeSafe AI decision API |
| [Variable](../../components/next/languages/variable-language.md) | camel-core-languages-starter | Stable | 4.4 | Gets a variable |
| [XML Tokenize](../../components/next/languages/xtokenize-language.md) | camel-stax-starter | Stable | 2.14 | Tokenize XML payloads |
| [XPath](../../components/next/languages/xpath-language.md) | camel-xpath-starter | Stable | 1.1 | Evaluates an XPath expression against an XML payload |
| [XQuery](../../components/next/languages/xquery-language.md) | camel-saxon-starter | Stable | 1.0 | Evaluates an XQuery expressions against an XML payload |

## Miscellaneous Extensions

Number of miscellaneous extensions: 0 in 0 JAR artifacts (0 deprecated)

    
| Extensions | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |

### Non-Spring-Boot Miscellaneous Extensions

    
| Extensions | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [A2A - Be an Agent](../../components/next/others/a2a-consumer.md) | undefined-starter |  |  |  |
| [A2A - Call an Agent](../../components/next/others/a2a-producer.md) | undefined-starter |  |  |  |
| [A2A - Reference](../../components/next/others/a2a-reference.md) | undefined-starter |  |  |  |
| [AI Observability](../../components/next/others/ai-observability.md) | camel-ai-observability-starter | Preview | 4.23 | GenAI observability support for Camel AI components (OpenTelemetry and Micrometer) |
| [AI Tool - Security](../../components/next/others/ai-tool-security.md) | undefined-starter |  |  |  |
| [Attachments](../../components/next/others/attachments.md) | camel-attachments-starter | Stable | 3.0 | Attachments (Jakarta Activation DataHandler) on Camel messages, as used by the mail, CXF and HTTP components, and the attachment functions of the simple language |
| [AWS Bedrock - Conversations and Tools](../../components/next/others/aws-bedrock-examples.md) | undefined-starter |  |  | A chat that remembers the earlier messages, and a model that calls your Java code, with the Converse API of Amazon Bedrock. |
| [AWS Bedrock - Requests in the Format of a Model](../../components/next/others/aws-bedrock-models.md) | undefined-starter |  |  | The JSON requests and the answers of Claude, Amazon Nova, Llama, Mistral, Titan, Cohere and Stable Image with the invoke operations of the Camel AWS Bedrock component. |
| [AWS S3 - Producer Operations](../../components/next/others/aws2-s3-producer-operations.md) | undefined-starter |  |  |  |
| [AWS S3 - Reading Objects](../../components/next/others/aws2-s3-consumer-examples.md) | undefined-starter |  |  |  |
| [AWS S3 - Streaming Upload](../../components/next/others/aws2-s3-streaming.md) | undefined-starter |  |  |  |
| [Azure Schema Registry](../../components/next/others/azure-schema-registry.md) | camel-azure-schema-registry-starter | Stable-deprecated | 4.2 | TokenCredential with a no-argument constructor that delegates to the DefaultAzureCredential of Azure Identity, so the Azure Schema Registry serializers can be given it by class name |
| [Azure Storage Blob - Reading Blobs](../../components/next/others/azure-storage-blob-consumer.md) | undefined-starter |  |  | Read the blobs of a container with Camel: which ones, move or delete them afterwards, large files, and several instances of an application. |
| [Azure Storage Blob - Writing and Managing Blobs](../../components/next/others/azure-storage-blob-operations.md) | undefined-starter |  |  | Examples for the operations of the Camel Azure Storage Blob component: large files, download links, copies, tags, access tiers, snapshots, versions and SAS tokens. |
| [Camel YAML DSL Validator Maven Plugin](../../components/next/others/camel-yaml-dsl-validator-maven-plugin.md) | undefined-starter |  |  |  |
| [Cassandra CQL - Repositories](../../components/next/others/cql-repositories.md) | undefined-starter |  |  |  |
| [Chaos](../../components/next/others/chaos.md) | camel-chaos-starter | Preview | 4.24 | Turn on faults in a running Camel application during development, and report how the routes cope |
| [Chaos - Report and Explorations](../../components/next/others/chaos-report.md) | undefined-starter |  |  |  |
| [Chaos - Rules](../../components/next/others/chaos-rules.md) | undefined-starter |  |  |  |
| [CLI Connector](../../components/next/others/cli-connector.md) | camel-cli-connector-starter | Stable | 3.19 | Let the Camel CLI see and manage the running application (status, start and stop routes, send messages, trace, debug) through files in ~/.camel or a WebSocket |
| [CLI Debug](../../components/next/others/cli-debug.md) | camel-cli-debug-starter | Stable | 4.17 | Turn on the Camel debugger at startup and wait for the Camel CLI to attach with camel debug --remote-attach, for development only |
| [Cloudevents](../../components/next/others/cloudevents.md) | camel-cloudevents-starter | Stable | 3.15 | Data type transformers that turn the CloudEvent headers of a Camel message into CloudEvents HTTP binding headers or a CloudEvents JSON event (specification 1.0) |
| [CXF - Attachments](../../components/next/others/cxf-attachments.md) | undefined-starter |  |  |  |
| [CXF - HTTP Transport](../../components/next/others/cxf-http.md) | undefined-starter |  |  |  |
| [CXF - SOAP Headers and Faults](../../components/next/others/cxf-soap-headers-faults.md) | undefined-starter |  |  |  |
| [CXF - Spring Configuration](../../components/next/others/cxf-spring.md) | undefined-starter |  |  |  |
| [CXF - WS-Security](../../components/next/others/cxf-ws-security.md) | undefined-starter |  |  |  |
| [CXF Platform HTTP](../../components/next/others/cxf-platform-http.md) | camel-cxf-platform-http-starter | Preview | 4.24 | Serve the SOAP services of cxf consumers on the platform-http server (Vert.x) in Camel Main and Camel JBang |
| [CXF Transport](../../components/next/others/cxf-transport.md) | camel-cxf-transport-starter | Stable | 2.8 | Camel Transport for Apache CXF |
| [Debug](../../components/next/others/debug.md) | camel-debug-starter | Stable | 3.15 | Turn on the Camel debugger at startup and expose it over JMX, so IDEs such as IntelliJ IDEA, Eclipse and VS Code can debug routes, for development only |
| [Diagram](../../components/next/others/diagram.md) | camel-diagram-starter | Stable | 4.21 | Render routes as diagrams, as PNG images or ASCII art text, for the Camel API, the Camel CLI and a developer console |
| [DJL - Models](../../components/next/others/djl-models.md) | undefined-starter |  |  |  |
| [Docling - Command Line](../../components/next/others/docling-cli.md) | undefined-starter |  |  |  |
| [Docling - Large Documents](../../components/next/others/docling-async-processing.md) | undefined-starter |  |  |  |
| [Docling - Many Documents at Once](../../components/next/others/docling-batch-processing.md) | undefined-starter |  |  |  |
| [Docling - Server](../../components/next/others/docling-serve.md) | undefined-starter |  |  |  |
| [DSL](../../components/next/others/dsl.md) | undefined-starter |  |  | The Camel components that load routes from files in the supported DSLs, such as Java, XML and YAML. |
| [DSL Modeline](../../components/next/others/dsl-modeline.md) | camel-dsl-modeline-starter | Stable-deprecated | 3.16 | Read the JBang //DEPS comment lines of route source files, so the Camel CLI adds these dependencies when it runs the routes |
| [File - Charsets](../../components/next/others/file-charset.md) | undefined-starter |  |  |  |
| [File - Files from Other Applications](../../components/next/others/file-locks.md) | undefined-starter |  |  |  |
| [File - Reading Files](../../components/next/others/file-reading.md) | undefined-starter |  |  |  |
| [File - Writing Files](../../components/next/others/file-writing.md) | undefined-starter |  |  |  |
| [FTP - Connections](../../components/next/others/ftp-connections.md) | undefined-starter |  |  |  |
| [FTP - Reading Files](../../components/next/others/ftp-reading.md) | undefined-starter |  |  |  |
| [HTTP - Authentication and TLS](../../components/next/others/http-security.md) | undefined-starter |  |  |  |
| [HTTP - Request Bodies](../../components/next/others/http-requests.md) | undefined-starter |  |  |  |
| [HTTP - Timeouts, Proxy and Connections](../../components/next/others/http-connections.md) | undefined-starter |  |  |  |
| [IBM watsonx.ai - Examples](../../components/next/others/ibm-watsonx-ai-examples.md) | undefined-starter |  |  |  |
| [Jandex](../../components/next/others/jandex.md) | camel-jandex-starter | Stable | 4.12 | Classpath scanning that reads the META-INF/jandex.idx index of the JARs to find annotated classes and subclasses, instead of scanning the JARs |
| [Jasypt](../../components/next/others/jasypt.md) | camel-jasypt-starter | Stable | 2.5 | Decrypt property values encrypted with Jasypt, written as ENC(…​), when Camel resolves property placeholders |
| [Java DSL (runtime compiled)](../../components/next/others/java-joor-dsl.md) | camel-java-joor-dsl-starter | Stable | 3.9 | Compile Java DSL route files (.java) at runtime with jOOR and load their routes |
| [Jaxb XML Dsl](../../components/next/others/java-xml-jaxb-dsl.md) | camel-xml-jaxb-dsl-starter | Stable | 3.9 | Load routes, route templates and REST DSL from XML files (.xml, .camel.xml) with JAXB, slower than the parser of camel-xml-io-dsl |
| [JFR](../../components/next/others/jfr.md) | camel-jfr-starter | Stable | 3.8 | Diagnose Camel applications with Java Flight Recorder |
| [JMS - Connections](../../components/next/others/jms-connections.md) | undefined-starter |  |  |  |
| [JMS - Consumers and Transactions](../../components/next/others/jms-consumer.md) | undefined-starter |  |  |  |
| [JMS - Message Mapping](../../components/next/others/jms-message-mapping.md) | undefined-starter |  |  |  |
| [JMS - Request-Reply](../../components/next/others/jms-request-reply.md) | undefined-starter |  |  |  |
| [JMS - Sending](../../components/next/others/jms-sending.md) | undefined-starter |  |  |  |
| [JPA - Idempotent Repository](../../components/next/others/jpa-idempotent-repository.md) | undefined-starter |  |  |  |
| [JPA - Reading Entities](../../components/next/others/jpa-consumer.md) | undefined-starter |  |  |  |
| [JPA - Storing and Queries](../../components/next/others/jpa-producer.md) | undefined-starter |  |  |  |
| [JPA - Transactions and Databases](../../components/next/others/jpa-transactions.md) | undefined-starter |  |  |  |
| [Jsoup](../../components/next/others/jsoup.md) | camel-jsoup-starter | Stable | 4.21 | Functions of the simple language to clean, parse and decode HTML with jsoup (htmlClean, htmlParse, htmlDecode) |
| [JTA](../../components/next/others/jta.md) | camel-jta-starter | Stable | 3.4 | Base JtaTransactionPolicy and JTA transaction error handler for transacted routes that use a JTA TransactionManager |
| [Kafka - Commits and Idempotency](../../components/next/others/kafka-commits.md) | undefined-starter |  |  |  |
| [Kafka - Errors](../../components/next/others/kafka-errors.md) | undefined-starter |  |  |  |
| [Kafka - More Settings](../../components/next/others/kafka-more.md) | undefined-starter |  |  |  |
| [Kafka - Schema Registry](../../components/next/others/kafka-schema-registry.md) | undefined-starter |  |  |  |
| [Kafka - Security](../../components/next/others/kafka-security.md) | undefined-starter |  |  |  |
| [Kafka - Transactions](../../components/next/others/kafka-transactions.md) | undefined-starter |  |  |  |
| [Kamelet - Writing a custom Kamelet](../../components/next/others/kamelet-custom.md) | undefined-starter |  |  |  |
| [Kamelet Main](../../components/next/others/kamelet-main.md) | camel-kamelet-main-starter | Preview | 3.11 | Main class that the Camel CLI uses to run routes and Kamelets from source files, downloading the dependencies they need at startup |
| [Kamelet Main Support](../../components/next/others/kamelet-main-support.md) | camel-kamelet-main-support-starter | Preview | 4.19 | Stub beans, data formats, languages, transformers and EIPs that Kamelet Main uses when the Camel CLI runs or transforms routes without their real dependencies |
| [Keycloak Consumer Operations](../../components/next/others/keycloak-consumer.md) | undefined-starter |  |  |  |
| [Keycloak Producer Operations](../../components/next/others/keycloak-producer.md) | undefined-starter |  |  |  |
| [Keycloak Security Policies](../../components/next/others/keycloak-security.md) | undefined-starter |  |  |  |
| [LangChain4j Agent - Files, Pictures and Audio](../../components/next/others/langchain4j-agent-multimodal.md) | undefined-starter |  |  |  |
| [LangChain4j Agent - Guardrails](../../components/next/others/langchain4j-agent-guardrails.md) | undefined-starter |  |  |  |
| [LangChain4j Agent - MCP Servers as Tools](../../components/next/others/langchain4j-agent-mcp.md) | undefined-starter |  |  |  |
| [LangChain4j Chunker](../../components/next/others/langchain4j-chunker.md) | camel-langchain4j-chunker-starter | Preview | 4.25 | Chunk a text or a document (such as a PDF or an Office file) into segments for embedding and retrieval-augmented generation (RAG), with the document splitters and parsers of LangChain4j |
| [LangChain4j Content Retriever](../../components/next/others/langchain4j-content-retriever.md) | camel-langchain4j-core-starter | Preview | 4.24 | Use Camel routes as LangChain4j content retrievers for retrieval-augmented generation |
| [LangChain4j Tokenizer](../../components/next/others/langchain4j-tokenizer.md) | camel-langchain4j-tokenizer-starter | Preview-deprecated | 4.8 | Deprecated: use camel-langchain4j-chunker, which now contains the Tokenizer EIP implementation, and its Chunk EIP |
| [LRA](../../components/next/others/lra.md) | camel-lra-starter | Stable | 2.21 | Run the Saga EIP with a MicroProfile LRA (Long Running Actions) coordinator |
| [Mail Microsoft Oauth](../../components/next/others/mail-microsoft-oauth.md) | camel-mail-microsoft-oauth-starter | Stable | 3.18.4 | Camel Mail OAuth2 Authenticator for Microsoft Exchange Online |
| [Main](../../components/next/others/main.md) | camel-main-starter | Stable | 3.0 | Run Camel standalone from a Java main class, configured with camel.main.\* and other options in application.properties |
| [MCP Server](../../components/next/others/mcp-server.md) | camel-mcp-server-starter | Preview | 4.22 | Expose ai-tool routes as MCP tools, ai-resource routes as MCP resources and ai-prompt routes as MCP prompts |
| [MCP Server - Protocol, Sessions and Several Instances](../../components/next/others/mcp-server-protocol.md) | undefined-starter |  |  |  |
| [MCP Server - Security](../../components/next/others/mcp-server-security.md) | undefined-starter |  |  |  |
| [MDC Logging](../../components/next/others/mdc.md) | camel-mdc-starter | Preview | 4.15 | Put the exchange, message, route, context and correlation ids, and chosen headers and exchange properties, into the logging MDC (Mapped Diagnostic Context) while Camel processes an exchange |
| [Micrometer Observability](../../components/next/others/observation.md) | camel-observation-starter | Stable-deprecated | 3.21 | Create Micrometer Observations for the messages that Camel routes receive and send, for tracing or metrics through the ObservationRegistry |
| [Micrometer Observability 2](../../components/next/others/micrometer-observability.md) | camel-micrometer-observability-starter | Preview | 4.15 | Trace Camel routes with Micrometer Tracing and Micrometer Observation, as an implementation of camel-telemetry |
| [Micrometer Prometheus](../../components/next/others/micrometer-prometheus.md) | camel-micrometer-prometheus-starter | Stable | 4.3 | Serve the Micrometer metrics of Camel and the JVM in Prometheus format on the management HTTP server of Camel Main (default path /observe/metrics) |
| [Microprofile Config](../../components/next/others/microprofile-config.md) | camel-microprofile-config-starter | Stable | 3.0 | Bridging Eclipse MicroProfile Config with Camel properties |
| [Microprofile Fault Tolerance](../../components/next/others/microprofile-fault-tolerance.md) | camel-microprofile-fault-tolerance-starter | Stable | 3.3 | Circuit Breaker EIP using MicroProfile Fault Tolerance |
| [Microprofile Health](../../components/next/others/microprofile-health.md) | camel-microprofile-health-starter | Stable | 3.0 | Expose Camel health checks via MicroProfile Health |
| [MINA SFTP - Change from SFTP](../../components/next/others/mina-sftp-migration.md) | undefined-starter |  |  |  |
| [MINA SFTP - Login](../../components/next/others/mina-sftp-authentication.md) | undefined-starter |  |  |  |
| [MINA SFTP - Security](../../components/next/others/mina-sftp-security.md) | undefined-starter |  |  |  |
| [MongoDB - Connections](../../components/next/others/mongodb-connections.md) | undefined-starter |  |  |  |
| [MongoDB - Operations](../../components/next/others/mongodb-operations.md) | undefined-starter |  |  |  |
| [MongoDB - Read Changes](../../components/next/others/mongodb-changes.md) | undefined-starter |  |  |  |
| [Oauth](../../components/next/others/oauth.md) | camel-oauth-starter | Preview | 4.12 | Processors that authenticate requests and clients with OAuth 2.0 and OpenID Connect (authorization code, client credentials, bearer token) against an identity provider such as Keycloak |
| [Observability Services](../../components/next/others/observability-services.md) | camel-observability-services-starter | Stable | 4.9 | Turn on health checks, Prometheus metrics and OpenTelemetry tracing with preset settings, served on the management port (default 9876) at /observe/health and /observe/metrics |
| [OpenAI - Batch API Operations](../../components/next/others/openai-batch.md) | undefined-starter |  |  |  |
| [OpenAI - Compatible Providers](../../components/next/others/openai-providers.md) | undefined-starter |  |  |  |
| [OpenAI - Decisions](../../components/next/others/openai-decisions.md) | undefined-starter |  |  |  |
| [OpenAI - Embeddings](../../components/next/others/openai-embeddings.md) | undefined-starter |  |  |  |
| [OpenAI - Embeddings, Moderation, Audio and Images](../../components/next/others/openai-operations.md) | undefined-starter |  |  |  |
| [OpenAI - Images](../../components/next/others/openai-images.md) | undefined-starter |  |  |  |
| [OpenAI - Moderation](../../components/next/others/openai-moderation.md) | undefined-starter |  |  |  |
| [OpenAI - Responses API](../../components/next/others/openai-responses.md) | undefined-starter |  |  |  |
| [OpenAI - Speech and Text](../../components/next/others/openai-audio.md) | undefined-starter |  |  |  |
| [OpenAI - Tools and MCP Servers](../../components/next/others/openai-mcp.md) | undefined-starter |  |  |  |
| [OpenAI - Webhook Events](../../components/next/others/openai-webhooks.md) | undefined-starter |  |  |  |
| [Openapi Java](../../components/next/others/openapi-java.md) | camel-openapi-java-starter | Stable | 3.1 | Generate the OpenAPI 3 specification of the Rest DSL services and serve it at the api context path of the Rest DSL |
| [Openapi Validator](../../components/next/others/openapi-validator.md) | camel-openapi-validator-starter | Stable | 4.7 | Validate the requests and responses of Rest DSL services against the OpenAPI specification with the Atlassian Swagger Request Validator |
| [OpenTelemetry](../../components/next/others/opentelemetry.md) | camel-opentelemetry-starter | Stable-deprecated | 3.5 | Distributed tracing using OpenTelemetry |
| [Opentelemetry2](../../components/next/others/opentelemetry2.md) | camel-opentelemetry2-starter | Stable | 4.11 | Trace Camel routes, processors and endpoint calls with OpenTelemetry, as an implementation of camel-telemetry |
| [Platform HTTP Jolokia](../../components/next/others/platform-http-jolokia.md) | camel-platform-http-jolokia-starter | Stable | 4.5 | Serve Jolokia (JMX over HTTP) on the management HTTP server of Camel Main (default path /observe/jolokia) |
| [Platform Http Main](../../components/next/others/platform-http-main.md) | camel-platform-http-main-starter | Stable | 4.0 | Embedded HTTP server (Vert.x) for Camel Main that serves the platform-http and Rest DSL routes, and the health, metrics and developer console endpoints on the management server |
| [Platform Http Vertx](../../components/next/others/platform-http-vertx.md) | camel-platform-http-vertx-starter | Stable | 3.2 | Implementation of the Platform HTTP Engine based on Vert.x Web |
| [PQC Hybrid Cryptography](../../components/next/others/pqc-hybrid.md) | undefined-starter |  |  |  |
| [PQC Key Lifecycle Management](../../components/next/others/pqc-key-lifecycle.md) | undefined-starter |  |  |  |
| [Protobuf Schema](../../components/next/others/protobuf-schema.md) | camel-protobuf-schema-starter | Preview | 4.24 | Protobuf schemas as .proto text for the protobuf data format, without generated classes |
| [Reactor](../../components/next/others/reactor.md) | camel-reactor-starter | Stable | 2.20 | Reactor based back-end for Camel’s reactive streams component |
| [Redis](../../components/next/others/redis.md) | camel-redis-starter | Stable | 3.5 | Aggregation repository and key-value repository that store their data in Redis with the Redisson client |
| [Resilience4j](../../components/next/others/resilience4j.md) | camel-resilience4j-starter | Stable | 3.0 | Circuit Breaker EIP using Resilience4j |
| [Resilience4j Micrometer](../../components/next/others/resilience4j-micrometer.md) | camel-resilience4j-micrometer-starter | Stable | 4.15 | Publish the metrics of the Resilience4j circuit breakers, time limiters and bulkheads of the Circuit Breaker EIP to Micrometer |
| [Resourceresolver Github](../../components/next/others/resourceresolver-github.md) | camel-resourceresolver-github-starter | Stable | 3.11 | Resource resolver to load files from GitHub |
| [RxJava](../../components/next/others/rxjava.md) | camel-rxjava-starter | Stable | 2.22 | RxJava based back-end for Camel’s reactive streams component |
| [Salesforce - Bulk API](../../components/next/others/salesforce-bulk-api.md) | undefined-starter |  |  |  |
| [Salesforce - Reports API](../../components/next/others/salesforce-reports.md) | undefined-starter |  |  |  |
| [Salesforce - REST API](../../components/next/others/salesforce-rest-api.md) | undefined-starter |  |  |  |
| [Salesforce - Streaming and Pub/Sub](../../components/next/others/salesforce-streaming.md) | undefined-starter |  |  |  |
| [Sanitizer](../../components/next/others/sanitizer.md) | camel-sanitizer-starter | Preview | 4.24 | Check during development and tests that the processors of the routes keep the contract of AsyncProcessor and that the commits of the consumers run exactly once, and report where they break it |
| [Semantic - Audit and Monitoring](../../components/next/others/semantic-audit.md) | undefined-starter |  |  |  |
| [Semantic - Declarations and Experts](../../components/next/others/semantic-rules.md) | undefined-starter |  |  |  |
| [Semantic Micrometer](../../components/next/others/semantic-micrometer.md) | camel-semantic-micrometer-starter | Preview | 4.24 | Export semantic assessments and expert measurements with Micrometer |
| [Semantic OpenAI](../../components/next/others/semantic-openai.md) | camel-semantic-openai-starter | Preview | 4.24 | Assess text and images with typed OpenAI Decisions through Semantic experts |
| [Semantic TypeSafe AI](../../components/next/others/semantic-typesafe-ai.md) | camel-semantic-typesafe-ai-starter | Preview | 4.24 | Semantic expert using the TypeSafe AI decision API |
| [Semantic Wolf Defender](../../components/next/others/semantic-wolf-defender.md) | camel-semantic-wolf-defender-starter | Preview | 4.23 | Detect prompt injection in text using local Wolf-Defender inference |
| [SFTP - Connections and Errors](../../components/next/others/sftp-connections.md) | undefined-starter |  |  |  |
| [SFTP - Login and Encryption](../../components/next/others/sftp-login.md) | undefined-starter |  |  |  |
| [Shiro](../../components/next/others/shiro.md) | camel-shiro-starter | Stable | 2.5 | Authenticate and authorize the messages of a route with Apache Shiro, with a route policy that reads the username and password from message headers or a security token |
| [Spring AI Chat - Memory](../../components/next/others/spring-ai-chat-memory.md) | undefined-starter |  |  |  |
| [Spring AI Chat - Tools and MCP](../../components/next/others/spring-ai-chat-tools.md) | undefined-starter |  |  |  |
| [Spring Cloud Config](../../components/next/others/spring-cloud-config.md) | camel-spring-cloud-config-starter | Stable | 4.12 | Resolve property placeholders from a Spring Cloud Config server (spring-config: prefix), and reload the CamelContext when the values change |
| [Spring Main](../../components/next/others/spring-main.md) | camel-spring-main-starter | Stable | 3.2 | Run Camel from a main class with classic Spring XML files (not Spring Boot) |
| [Spring RabbitMQ - Connections](../../components/next/others/spring-rabbitmq-connections.md) | undefined-starter |  |  |  |
| [Spring RabbitMQ - Exchanges and Queues](../../components/next/others/spring-rabbitmq-exchanges.md) | undefined-starter |  |  |  |
| [Spring RabbitMQ - Receiving Messages](../../components/next/others/spring-rabbitmq-consumer.md) | undefined-starter |  |  |  |
| [Spring RabbitMQ - Sending Messages](../../components/next/others/spring-rabbitmq-producer.md) | undefined-starter |  |  |  |
| [Spring Redis - All Commands](../../components/next/others/spring-redis-commands.md) | undefined-starter |  |  |  |
| [Spring Redis - JSON Documents](../../components/next/others/spring-redis-json.md) | undefined-starter |  |  |  |
| [Spring Security](../../components/next/others/spring-security.md) | camel-spring-security-starter | Stable | 2.3 | Role-based authorization of routes with Spring Security, with a policy that lets only a principal with the required authority run the route |
| [Spring XML](../../components/next/others/spring-xml.md) | camel-spring-xml-starter | Stable | 3.9 | XML DSL inside Spring XML files: the camelContext element and the Camel factory beans in a beans file |
| [Springdoc](../../components/next/others/springdoc.md) | openapi-java-starter |  | 3.14 | Springdoc Swagger UI for openapi-java in spring boot |
| [SQL - Aggregation Repository](../../components/next/others/sql-aggregation-repository.md) | undefined-starter |  |  |  |
| [SQL - Connections](../../components/next/others/sql-connections.md) | undefined-starter |  |  |  |
| [SQL - Idempotent Repository](../../components/next/others/sql-idempotent-repository.md) | undefined-starter |  |  |  |
| [SQL - More Queries](../../components/next/others/sql-queries.md) | undefined-starter |  |  |  |
| [Telemetry](../../components/next/others/telemetry.md) | camel-telemetry-starter | Preview | 4.11 | Common tracing API of camel-opentelemetry2, camel-micrometer-observability and camel-telemetry-dev, not used directly |
| [Telemetry Dev](../../components/next/others/telemetry-dev.md) | camel-telemetry-dev-starter | Preview-deprecated | 4.11 | Write the traces of Camel routes to the application log, in default, tree or JSON format, to check tracing during development |
| [Test DST](../../components/next/others/test-dst.md) | camel-test-dst-starter | Preview | 4.24 | Deterministic simulation testing for Camel consumers: seeded virtual-time scheduler, fault injection, invariants and seed replay |
| [Test JUnit5](../../components/next/others/test-junit5.md) | camel-test-junit5-starter | Stable | 3.0 | Camel unit testing with JUnit 5 |
| [Test JUnit6](../../components/next/others/test-junit6.md) | camel-test-junit6-starter | Stable | 4.17 | Camel unit testing with JUnit 6 |
| [Test Main JUnit5](../../components/next/others/test-main-junit5.md) | camel-test-main-junit5-starter | Stable | 3.16 | Camel unit testing with Main and JUnit 5 |
| [Test Main JUnit6](../../components/next/others/test-main-junit6.md) | camel-test-main-junit6-starter | Stable | 4.17 | Camel unit testing with Main and JUnit 6 |
| [Test Spring JUnit5](../../components/next/others/test-spring-junit5.md) | camel-test-spring-junit5-starter | Stable | 3.0 | Camel unit testing with Spring and JUnit 5 |
| [Test Spring JUnit6](../../components/next/others/test-spring-junit6.md) | camel-test-spring-junit6-starter | Stable | 4.17 | Camel unit testing with Spring and JUnit 6 |
| [Tracing](../../components/next/others/tracing.md) | camel-tracing-starter | Stable-deprecated | 3.5 | Common tracing API of camel-opentelemetry and camel-observation, not used directly |
| [Undertow Spring Security](../../components/next/others/undertow-spring-security.md) | camel-undertow-spring-security-starter | Stable | 3.3 | Secure the consumers of the undertow component with Spring Security bearer tokens, with Keycloak role mapping |
| [Write Ahead Log Strategy for Resume API](../../components/next/others/wal.md) | camel-wal-starter | Stable | 3.20 | Resume strategy that keeps the records in processing and processed in a local write-ahead log, wrapping another resume strategy |
| [XML Io Dsl](../../components/next/others/java-xml-io-dsl.md) | camel-xml-io-dsl-starter | Stable | 3.9 | Load routes, route templates, REST DSL and beans from XML files (.xml, .camel.xml) with a fast parser generated for the Camel model |
| [YAML DSL](../../components/next/others/yaml-dsl.md) | camel-yaml-dsl-starter | Stable | 3.9 | Load routes, route templates, REST DSL and beans from YAML files (.yaml, .camel.yaml), and Kamelets from .kamelet.yaml files |

## Cluster Services

The following cluster service starters provide high-availability clustering support for Camel applications. These are infrastructure starters that do not directly map to a Camel component but provide clustering capabilities.

  
| Cluster Service | Artifact | Description |
| --- | --- | --- |
| [Consul Cluster Service](starters/consul-cluster-service.md) | camel-consul-cluster-service-starter | Cluster service implementation using HashiCorp Consul for distributed coordination and leader election. |
| [File Cluster Service](starters/file-cluster-service.md) | camel-file-cluster-service-starter | Cluster service implementation using file-based locking for simple clustering scenarios. |
| [Infinispan Cluster Service](starters/infinispan-cluster-service.md) | camel-infinispan-cluster-service-starter | Cluster service implementation using Infinispan distributed cache for clustering. |
| [JGroups Raft Cluster Service](starters/jgroups-raft-cluster-service.md) | camel-jgroups-raft-cluster-service-starter | Cluster service implementation using JGroups with Raft consensus protocol. |
| [Kubernetes Cluster Service](starters/kubernetes-cluster-service.md) | camel-kubernetes-cluster-service-starter | Cluster service implementation using Kubernetes native mechanisms for clustering. |
| [Zookeeper Cluster Service](starters/zookeeper-cluster-service.md) | camel-zookeeper-cluster-service-starter | Cluster service implementation using Apache Zookeeper for distributed coordination. |