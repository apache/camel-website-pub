# AWS Kinesis Firehose

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send records to Amazon Data Firehose (before: Kinesis Data Firehose). Firehose collects them for some minutes, and writes them as files to S3, or to Redshift, OpenSearch or Snowflake.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-kinesis.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-kinesis.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-kinesis</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-kinesis-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-kinesis</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-kinesis` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Example

This route sends each order from a JMS queue to the delivery stream `orders`:

**Java**

```java
from("jms:queue:orders")
    .convertBodyTo(String.class)
    .setBody(simple("${body}\\n"))
    .to("aws2-kinesis-firehose:orders");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders"/>
  <convertBodyTo type="String"/>
  <setBody>
    <simple>${body}\n</simple>
  </setBody>
  <to uri="aws2-kinesis-firehose:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - convertBodyTo:
            type: String
        - setBody:
            expression:
              simple:
                expression: '${body}\n'
        - to:
            uri: aws2-kinesis-firehose:orders
```

Firehose joins the records to one file, **without anything between them**. So add a line break, as above, when each record should be a line of its own.

The delivery stream must exist. After the call, the header `CamelAwsKinesisFirehoseRecordId` has the ID of the record.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-kinesis-firehose.use-default-credentials-provider = true
camel.component.aws2-kinesis-firehose.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `firehose:PutRecord` and `firehose:PutRecordBatch`.

## Send Many Records in One Go

With `operation=sendBatchRecord`, one request sends up to 500 records. The body is a list of them:

_Java-only: the records are objects of the AWS library_

```java
from("direct:batch")
    .process(e -> e.getMessage().setBody(List.of(
        Record.builder()
            .data(SdkBytes.fromUtf8String("First\n")).build(),
        Record.builder()
            .data(SdkBytes.fromUtf8String("Second\n")).build())))
    .to("aws2-kinesis-firehose:orders?operation=sendBatchRecord")
    .log("${header.CamelAwsKinesisFirehoseFailedRecordCount} failed");
```

**The route does not fail when Firehose refuses some of them.** So check the header `CamelAwsKinesisFirehoseFailedRecordCount`.

## Manage Delivery Streams

With the option `operation`, or the header `CamelAwsKinesisFirehoseOperation`, a route can also manage delivery streams. They do not use the name in the address of the endpoint:

 
| Operation | What it needs |
| --- | --- |
| `createDeliveryStream` | A `CreateDeliveryStreamRequest` of the AWS library as the body |
| `updateDestination` | An `UpdateDestinationRequest` as the body |
| `describeDeliveryStream` | The name in the header `CamelAwsKinesisFirehoseDeliveryStreamName`. Afterwards, the status is in the header `CamelAwsKinesisFirehoseDeliveryStreamStatus` |
| `deleteDeliveryStream` | The name in the same header |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Kinesis Firehose endpoint is configured using URI syntax:

```
aws2-kinesis-firehose:streamName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **streamName** (producer) | **Required** The name of the Firehose delivery stream that the producer sends the records to: one record with PutRecord, or, for the sendBatchRecord operation with a List body, the records of the List with PutRecordBatch. The other operations take the delivery stream from the request in the body, or from the CamelAwsKinesisFirehoseDeliveryStreamName header. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cborEnabled** (common) | The Firehose client does not use the CBOR format of the AWS SDK: it always uses JSON. When false, the endpoint only sets the JVM system property aws.cborEnabled to false when it starts, and clears it when it stops. The property applies to the AWS SDK clients that use CBOR, such as those of Kinesis, created in the JVM while it is set. | true | boolean |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **operation** (producer) | 
The operation to perform. If not set, the producer sends the message body as one record, with PutRecord. sendBatchRecord sends several records with PutRecordBatch, and createDeliveryStream, deleteDeliveryStream, describeDeliveryStream and updateDestination call the Firehose API of the same name. The CamelAwsKinesisFirehoseOperation header overrides it.

Enum values:

-   sendBatchRecord
    
-   createDeliveryStream
    
-   deleteDeliveryStream
    
-   describeDeliveryStream
    
-   updateDestination
    





 |  | KinesisFirehose2Operations |
| **region** (producer) | 

The AWS region of Amazon Data Firehose, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **useDefaultCredentialsProvider** (common) | Whether the Firehose client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonKinesisFirehoseClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.firehose.FirehoseClient for all the requests of this endpoint, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. |  | FirehoseClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Firehose connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Firehose connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Firehose uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonKinesisFirehoseClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonKinesisFirehoseClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Firehose trusts every TLS certificate without checking it, with or without an endpoint override. Use it only for testing, for example against a local emulator. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the Firehose client loads the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether the Firehose client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-kinesis-firehose.`

All 20 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cborEnabled** (common) | The Firehose client does not use the CBOR format of the AWS SDK: it always uses JSON. When false, the endpoint only sets the JVM system property aws.cborEnabled to false when it starts, and clears it when it stops. The property applies to the AWS SDK clients that use CBOR, such as those of Kinesis, created in the JVM while it is set. | true | boolean |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | KinesisFirehose2Configuration |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation to perform. If not set, the producer sends the message body as one record, with PutRecord. sendBatchRecord sends several records with PutRecordBatch, and createDeliveryStream, deleteDeliveryStream, describeDeliveryStream and updateDestination call the Firehose API of the same name. The CamelAwsKinesisFirehoseOperation header overrides it.

Enum values:

-   sendBatchRecord
    
-   createDeliveryStream
    
-   deleteDeliveryStream
    
-   describeDeliveryStream
    
-   updateDestination
    





 |  | KinesisFirehose2Operations |
| **region** (producer) | 

The AWS region of Amazon Data Firehose, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (common) | Whether the Firehose client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **amazonKinesisFirehoseClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.firehose.FirehoseClient for all the requests of this endpoint, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. |  | FirehoseClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Firehose connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Firehose connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Firehose uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonKinesisFirehoseClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonKinesisFirehoseClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Firehose trusts every TLS certificate without checking it, with or without an endpoint override. Use it only for testing, for example against a local emulator. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the Firehose client loads the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether the Firehose client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Kinesis Firehose component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsKinesisFirehoseRecordId** (producer) Constant: [`RECORD_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#RECORD_ID) | Set by the producer after it sent a single record: the ID that Firehose gave the record. |  | String |
| **CamelAwsKinesisFirehoseOperation** (producer) Constant: [`KINESIS_FIREHOSE_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#KINESIS_FIREHOSE_OPERATION) | 
The operation to perform, which overrides the operation option: sendBatchRecord, createDeliveryStream, deleteDeliveryStream, describeDeliveryStream or updateDestination.

Enum values:

-   sendBatchRecord
    
-   createDeliveryStream
    
-   deleteDeliveryStream
    
-   describeDeliveryStream
    
-   updateDestination
    





 |  | KinesisFirehose2Operations |
| **CamelAwsKinesisFirehoseDeliveryStreamName** (producer) Constant: [`KINESIS_FIREHOSE_STREAM_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#KINESIS_FIREHOSE_STREAM_NAME) | The name of the delivery stream that the deleteDeliveryStream and describeDeliveryStream operations act on, when the body is not their request. The other operations and the sending of a single record do not use it. |  | String |
| **CamelAwsKinesisFirehoseDeliveryStreamArn** (createDeliveryStream) Constant: [`DELIVERY_STREAM_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#DELIVERY_STREAM_ARN) | Set after the createDeliveryStream and describeDeliveryStream operations: the ARN of the delivery stream. |  | String |
| **CamelAwsKinesisFirehoseFailedRecordCount** (sendBatchRecord) Constant: [`FAILED_RECORD_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#FAILED_RECORD_COUNT) | Set after the sendBatchRecord operation: the number of records that Firehose did not write (the FailedPutCount of the response). The producer does not send them again, and the exchange does not fail. |  | Integer |
| **CamelAwsKinesisFirehoseEncrypted** (sendBatchRecord) Constant: [`ENCRYPTED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#ENCRYPTED) | Set after the sendBatchRecord operation: whether server-side encryption (SSE) was enabled for the PutRecordBatch request. |  | Boolean |
| **CamelAwsKinesisFirehoseDeliveryStreamStatus** (describeDeliveryStream) Constant: [`DELIVERY_STREAM_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/firehose/KinesisFirehose2Constants.html#DELIVERY_STREAM_STATUS) | Set after the describeDeliveryStream operation: the status of the delivery stream, such as CREATING, ACTIVE or DELETING. |  | String |

## Message Body

The message body at each side of the AWS Kinesis Firehose component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The data of the record, when no operation is set: text, bytes, a stream or a file. A Map, a List or a POJO fails, and a number is sent as its binary value: marshal it or convert it to text first. sendBatchRecord takes a List of the Record of the Firehose SDK or a PutRecordBatchRequest, and the other operations their request of the AWS SDK, or for deleteDeliveryStream and describeDeliveryStream the CamelAwsKinesisFirehoseDeliveryStreamName header.

-   With `operation=sendBatchRecord`: `list` or `pojo`
    
-   With `operation=createDeliveryStream`: `pojo` (`software.amazon.awssdk.services.firehose.model.CreateDeliveryStreamRequest`)
    
-   With `operation=updateDestination`: `pojo` (`software.amazon.awssdk.services.firehose.model.UpdateDestinationRequest`)
    
-   With `operation=deleteDeliveryStream`: `any`
    
-   With `operation=describeDeliveryStream`: `any`
    





 |
| **Producer output** | `unchanged` | 

Unchanged after a send, with the id of the record in a header; the response of the AWS SDK for the operations.

-   With `operation=sendBatchRecord`: `pojo` (`software.amazon.awssdk.services.firehose.model.PutRecordBatchResponse`)
    
-   With `operation=createDeliveryStream`: `pojo` (`software.amazon.awssdk.services.firehose.model.CreateDeliveryStreamResponse`)
    
-   With `operation=deleteDeliveryStream`: `pojo` (`software.amazon.awssdk.services.firehose.model.DeleteDeliveryStreamResponse`)
    
-   With `operation=describeDeliveryStream`: `pojo` (`software.amazon.awssdk.services.firehose.model.DescribeDeliveryStreamResponse`)
    
-   With `operation=updateDestination`: `pojo` (`software.amazon.awssdk.services.firehose.model.UpdateDestinationResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).