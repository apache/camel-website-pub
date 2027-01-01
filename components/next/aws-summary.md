# AWS

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has components for 38 services of [Amazon Web Services](https://aws.amazon.com/). They all log in the same way, which is explained here.

## Which One

 
| You want to | Component |
| --- | --- |
| **Messages and events** |
| Work through messages one by one | [SQS](aws2-sqs-component.md) |
| Send a message to many receivers | [SNS](aws2-sns-component.md) |
| Read and write a stream of records | [Kinesis](aws2-kinesis-component.md) |
| Collect records into files or tables | [Kinesis Firehose](aws2-kinesis-firehose-component.md) |
| Send events to an event bus | [EventBridge](aws2-eventbridge-component.md) |
| Send mails | [SES](aws2-ses-component.md) |
| **Files and data** |
| Read and write files in a bucket | [S3](aws2-s3-component.md) |
| Read and write items of a DynamoDB table | [DynamoDB](aws2-ddb-component.md) |
| Get the changes of a DynamoDB table | [DynamoDB Streams](aws2-ddbstream-component.md) |
| Run SQL on files in S3 | [Athena](aws2-athena-component.md) |
| Run SQL on a data warehouse | [Redshift Data](aws2-redshift-data-component.md) |
| Keep values over time, such as of sensors | [Timestream](aws2-timestream-component.md) |
| Find similar texts or pictures by vectors | [S3 Vectors](aws2-s3-vectors-component.md) |
| **AI** |
| Ask a model such as Claude, Nova or Llama | [Bedrock](aws-bedrock-component.md) |
| Ask questions about your documents | [Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md) |
| Load documents for these questions | [Bedrock Agent](aws-bedrock-agent-component.md) |
| Find text and tables in a scan | [Textract](aws2-textract-component.md) |
| Find faces and things in a picture | [Rekognition](aws2-rekognition-component.md) |
| Find the language, names or mood of a text | [Comprehend](aws2-comprehend-component.md) |
| Translate a text | [Translate](aws2-translate-component.md) |
| Turn speech into text | [Transcribe](aws2-transcribe-component.md) |
| Turn text into speech | [Polly](aws2-polly-component.md) |
| **Run something** |
| Call a function | [Lambda](aws2-lambda-component.md) |
| Start a workflow | [Step Functions](aws2-step-functions-component.md) |
| Start and stop virtual machines | [EC2](aws2-ec2-component.md) |
| Manage clusters of containers | [ECS](aws2-ecs-component.md) |
| Manage Kubernetes clusters | [EKS](aws2-eks-component.md) |
| Manage message brokers | [MQ](aws2-mq-component.md) |
| Manage Kafka clusters | [MSK](aws2-msk-component.md) |
| **Security and watching** |
| Keep passwords out of your routes | [Secrets Manager](aws-secrets-manager-component.md) |
| Keep settings in one place | [Parameter Store](aws-parameter-store-component.md) |
| Create, turn on and off encryption keys | [KMS](aws2-kms-component.md) |
| Manage users, groups and keys | [IAM](aws2-iam-component.md) |
| Get a login for a limited time | [STS](aws2-sts-component.md) |
| Send your own metrics | [CloudWatch](aws2-cw-component.md) |
| See who did what in your account | [CloudTrail](aws-cloudtrail-component.md) |
| Check the rules for your resources | [Config](aws-config-component.md) |
| Collect security findings | [Security Hub](aws-security-hub-component.md) |

For a broker or a database that AWS runs for you, use the normal Camel component: [JMS](jms-component.md) for Amazon MQ, [Kafka](kafka-component.md) for MSK, and [SQL](sql-component.md) for RDS and Aurora.

## Login

A route with an AWS component does not start before you say how to log in. In most cases, this is the right way:

```properties
camel.component.aws2-s3.use-default-credentials-provider = true
```

It works the same as the AWS command line, so there is no secret in your application:

 
| Where it runs | What to do |
| --- | --- |
| On your machine | Run `aws configure` once. Camel reads the same files |
| On EC2 | Give the machine an instance profile with the rights that your route needs |
| On ECS or Lambda | Give the task or the function a role |
| On EKS | Give the Kubernetes service account of the pod a role, with [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html). |
| Somewhere else | Set the environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` |

When there is more than one, AWS takes the first that it finds, in [this order](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html).

There are three other ways. All options are on the component, as above, and also on each endpoint:

 
| Login with | Options |
| --- | --- |
| A profile of the AWS files | `useProfileCredentialsProvider=true` and `profileCredentialsName=test` |
| An access key | `accessKey` and `secretKey`. The key does not expire, so keep it in a [vault](../../manual/vaults.md) or in an environment variable |
| A key for a limited time | `useSessionCredentials=true`, `accessKey`, `secretKey` and `sessionToken`. Camel does not renew it, so the calls fail when it has expired |

Use only one of them. When you set more, Camel takes the first: the default login, the profile, the key for a limited time, and last the access key.

When you write a key into an endpoint, put it in `RAW()`, such as `secretKey=RAW({{aws.secret}})`. Otherwise, a plus sign in it becomes a space.

### Region

Each service runs in a region. Set it with `camel.component.aws2-s3.region = eu-west-1`, for example. Without it, AWS takes the variable `AWS_REGION`, the region from `aws configure`, or the one where your machine runs. When there is none, the route does not start.

### Your Own Client

For settings that Camel does not have, such as timeouts, make the client yourself. When there is exactly one in the registry, Camel uses it, and none of the login options:

_Java-only: the client is an object of the AWS library_

```java
import java.time.Duration;
import org.apache.camel.BindToRegistry;
import software.amazon.awssdk.services.s3.S3Client;

public class MyAws {

    @BindToRegistry
    public S3Client s3() {
        return S3Client.builder()
            .overrideConfiguration(c ->
                c.apiCallTimeout(Duration.ofSeconds(30)))
            .build();
    }
}
```

For a proxy, use the options `proxyHost`, `proxyPort` and `proxyProtocol`.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws s3 --background
```

Tell the component to use it:

```properties
camel.component.aws2-s3.access-key = accesskey
camel.component.aws2-s3.secret-key = secretkey
camel.component.aws2-s3.region = us-east-1
camel.component.aws2-s3.override-endpoint = true
camel.component.aws2-s3.uri-endpoint-override = http://localhost:4566
```

It works with these names: `s3`, `sqs`, `sns`, `kinesis`, `dynamodb`, `event-bridge`, `lambda`, `secrets-manager`, `ssm`, `kms`, `iam`, `sts`, `cloud-watch`, `config`, `ec2` and `transcribe`. They all use the port 4566, so start one at a time.

## AWS components

All AWS components of Camel:

[AWS Athena](aws2-athena-component.md)

Run SQL queries with AWS Athena and read the state and the results of query executions.

[AWS Bedrock](aws-bedrock-component.md)

Invoke Amazon Bedrock foundation models with the InvokeModel and Converse APIs, and check content with Bedrock guardrails.

[AWS Bedrock Agent](aws-bedrock-agent-component.md)

Start and list the ingestion jobs that sync a data source into an Amazon Bedrock knowledge base, and poll the status of one.

[AWS Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md)

Query Amazon Bedrock knowledge bases, and invoke Amazon Bedrock agents, inline agents and flows.

[AWS CloudTrail](aws-cloudtrail-component.md)

Receive the management events of an AWS account from Amazon CloudTrail.

[AWS CloudWatch](aws2-cw-component.md)

Send metric data to Amazon CloudWatch, list metrics and describe alarms.

[AWS Comprehend](aws2-comprehend-component.md)

Analyze text with Amazon Comprehend: detect its dominant language, entities, key phrases, sentiment, syntax, personal data (PII) and toxic content, or classify it with a document classifier endpoint.

[AWS Config Service](aws-config-component.md)

Create, update and delete AWS Config rules and conformance packs, and describe the compliance of the rules.

[AWS DynamoDB](aws2-ddb-component.md)

Store and retrieve data from AWS DynamoDB.

[AWS DynamoDB Streams](aws2-ddbstream-component.md)

Receive the change records of a table from AWS DynamoDB Streams.

[AWS Elastic Compute Cloud (EC2)](aws2-ec2-component.md)

Launch, start, stop, reboot, terminate, describe, monitor and tag instances in AWS Elastic Compute Cloud (EC2).

[AWS Elastic Container Service (ECS)](aws2-ecs-component.md)

Create, describe, list and delete clusters of AWS Elastic Container Service (ECS).

[AWS Elastic Kubernetes Service (EKS)](aws2-eks-component.md)

Create, describe, list and delete clusters of Amazon Elastic Kubernetes Service (EKS).

[AWS Eventbridge](aws2-eventbridge-component.md)

Send events to AWS EventBridge, manage the rules and targets of an event bus, and receive the events of a rule through an Amazon SQS queue.

[AWS Identity and Access Management (IAM)](aws2-iam-component.md)

Manage users, groups, roles, managed policies, access keys and instance profiles in AWS Identity and Access Management (IAM).

[AWS Key Management Service (KMS)](aws2-kms-component.md)

Create, describe, list, enable, disable and schedule the deletion of keys, and encrypt, decrypt and generate data keys, in AWS Key Management Service (KMS).

[AWS Kinesis](aws2-kinesis-component.md)

Send records to and receive records from Amazon Kinesis Data Streams.

[AWS Kinesis Firehose](aws2-kinesis-firehose-component.md)

Send records to Amazon Data Firehose and manage its delivery streams.

[AWS Lambda](aws2-lambda-component.md)

Manage and invoke AWS Lambda functions.

[AWS Managed Streaming for Apache Kafka (MSK)](aws2-msk-component.md)

Create, describe, delete and list clusters in Amazon Managed Streaming for Apache Kafka (MSK).

[AWS MQ](aws2-mq-component.md)

Create, describe, update, reboot, delete and list brokers in Amazon MQ.

[AWS Parameter Store](aws-parameter-store-component.md)

Manage parameters using AWS Systems Manager (SSM) Parameter Store.

[AWS Polly](aws2-polly-component.md)

Synthesize speech from text or SSML with Amazon Polly, and manage its pronunciation lexicons and speech synthesis tasks.

[AWS RedshiftData](aws2-redshift-data-component.md)

Run SQL statements and read database metadata in Amazon Redshift through the Amazon Redshift Data API.

[AWS Rekognition](aws2-rekognition-component.md)

Analyze images with Amazon Rekognition: detect faces, labels, moderation labels, text, celebrities and protective equipment, compare and search faces, and manage face collections, users and media analysis jobs.

[AWS S3 Storage Service](aws2-s3-component.md)

Store and retrieve objects from AWS S3 Storage Service.

[AWS S3 Vectors](aws2-s3-vectors-component.md)

Store and query vector embeddings using AWS S3 Vectors with similarity search.

[AWS Secrets Manager](aws-secrets-manager-component.md)

Create, get, list, update, rotate, replicate, delete and restore secrets in AWS Secrets Manager.

[AWS Security Hub](aws-security-hub-component.md)

Import, query and update security findings in AWS Security Hub.

[AWS Security Token Service (STS)](aws2-sts-component.md)

Get temporary AWS credentials from AWS Security Token Service (STS) by assuming an IAM role or with a session or federation token.

[AWS Simple Email Service (SES)](aws2-ses-component.md)

Send emails through Amazon Simple Email Service (SES).

[AWS Simple Notification System (SNS)](aws2-sns-component.md)

Publish messages to a topic of Amazon Simple Notification Service (SNS).

[AWS Simple Queue Service (SQS)](aws2-sqs-component.md)

Send messages to and receive messages from a queue of Amazon Simple Queue Service (SQS).

[AWS StepFunctions](aws2-step-functions-component.md)

Manage the state machines and activities of AWS Step Functions, and start, stop and inspect their executions.

[AWS Textract](aws2-textract-component.md)

Detect the text of documents and analyze their forms, tables, invoices and receipts with Amazon Textract.

[AWS Timestream](aws2-timestream-component.md)

Write records to and query the time-series data of Amazon Timestream for LiveAnalytics, and manage its databases, tables, batch load tasks and scheduled queries.

[AWS Transcribe](aws2-transcribe-component.md)

Transcribe speech in audio and video files in S3 to text with Amazon Transcribe, and manage its custom vocabularies, vocabulary filters and language models.

[AWS Translate](aws2-translate-component.md)

Translate text from a source language into a target language with Amazon Translate.