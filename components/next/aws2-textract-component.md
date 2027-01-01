# AWS Textract

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read the text in pictures and scanned documents with Amazon Textract, also with its tables, forms, invoices and receipts.

-   **Category**: Cloud, Document
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-textract.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-textract</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-textract-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-textract` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Example

This route reads each picture from a folder, and asks for its text:

**Java**

```java
from("file:scans?include=.*[.](png|jpg)")
    .to("aws2-textract:scans")
    .log("${body.blocks.size} blocks found");
```

**XML**

```xml
<route>
  <from uri="file:scans?include=.*[.](png|jpg)"/>
  <to uri="aws2-textract:scans"/>
  <log message="${body.blocks.size} blocks found"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:scans
      parameters:
        include: ".*[.](png|jpg)"
      steps:
        - to:
            uri: aws2-textract:scans
        - log:
            message: "${body.blocks.size} blocks found"
```

The body is the answer of AWS. It is a list of blocks: one for the page, one for each line, and one for each word. To get the plain text, take the lines:

_Java-only: the blocks are objects of the AWS library_

```java
from("direct:text")
    .to("aws2-textract:scans")
    .process(e -> {
        var answer = e.getMessage().getBody(DetectDocumentTextResponse.class);
        e.getMessage().setBody(answer.blocks().stream()
            .filter(b -> b.blockType() == BlockType.LINE)
            .map(Block::text)
            .collect(Collectors.joining("\n")));
    });
```

The word `scans` after the colon is only a label.

## Where the Document Is

-   **In the body**, as bytes, for a picture or a PDF file with one page.
    
-   **In S3**, with the options `s3Bucket` and `s3Object`, or the headers `CamelAwsTextractS3Bucket` and `CamelAwsTextractS3Object`. The option wins over the header. When Camel knows both the bucket and the object, it does not use the body.
    

Documents with several pages must be in S3, and need the operations of the next section.

## Documents with Several Pages

For a PDF file with several pages, Textract works in the background. Start a job, and ask until it is done:

**Java**

```java
from("direct:manyPages")
    .setHeader("CamelAwsTextractS3Object", simple("${header.file}"))
    .to("aws2-textract:scans?operation=startDocumentTextDetection"
        + "&s3Bucket=my-scans")
    .setHeader("state", constant("IN_PROGRESS"))
    .loopDoWhile(simple("${header.state} == 'IN_PROGRESS'"))
        .delay(5000).end()
        .to("aws2-textract:scans?operation=getDocumentTextDetection")
        .setHeader("state", simple("${body.jobStatusAsString}"))
    .end()
    .log("${header.state} with ${body.blocks.size} blocks");
```

**XML**

```xml
<route>
  <from uri="direct:manyPages"/>
  <setHeader name="CamelAwsTextractS3Object">
    <simple>${header.file}</simple>
  </setHeader>
  <to uri="aws2-textract:scans?operation=startDocumentTextDetection&amp;s3Bucket=my-scans"/>
  <setHeader name="state">
    <constant>IN_PROGRESS</constant>
  </setHeader>
  <loop doWhile="true">
    <simple>${header.state} == 'IN_PROGRESS'</simple>
    <delay>
      <constant>5000</constant>
    </delay>
    <to uri="aws2-textract:scans?operation=getDocumentTextDetection"/>
    <setHeader name="state">
      <simple>${body.jobStatusAsString}</simple>
    </setHeader>
  </loop>
  <log message="${header.state} with ${body.blocks.size} blocks"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:manyPages
      steps:
        - setHeader:
            name: CamelAwsTextractS3Object
            expression:
              simple:
                expression: "${header.file}"
        - to:
            uri: aws2-textract:scans
            parameters:
              operation: startDocumentTextDetection
              s3Bucket: my-scans
        - setHeader:
            name: state
            expression:
              constant:
                expression: IN_PROGRESS
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${header.state} == 'IN_PROGRESS'"
            steps:
              - delay:
                  expression:
                    constant:
                      expression: 5000
              - to:
                  uri: aws2-textract:scans
                  parameters:
                    operation: getDocumentTextDetection
              - setHeader:
                  name: state
                  expression:
                    simple:
                      expression: "${body.jobStatusAsString}"
        - log:
            message: "${header.state} with ${body.blocks.size} blocks"
```

The first step puts the ID of the job into the header `CamelAwsTextractJobId`, and the second one reads it from there. The status is `SUCCEEDED`, `PARTIAL_SUCCESS` or `FAILED` at the end.

A long answer comes in pages. When there is a next page, the header `CamelAwsTextractNextToken` is set, so call the same step again.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-textract.use-default-credentials-provider = true
camel.component.aws2-textract.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `textract:DetectDocumentText`.

For a document in S3, it also needs `s3:GetObject`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsTextractOperation`. Without it, the operation is `detectDocumentText`. The body is always the answer of AWS.

   
| What you want | One page | Several pages: start | Several pages: get |
| --- | --- | --- | --- |
| The text | `detectDocumentText` | `startDocumentTextDetection` | `getDocumentTextDetection` |
| Tables and forms | `analyzeDocument` | `startDocumentAnalysis` | `getDocumentAnalysis` |
| Invoices and receipts | `analyzeExpense` | `startExpenseAnalysis` | `getExpenseAnalysis` |

For tables and forms, say what to look for with the header `CamelAwsTextractFeatureTypes`, such as `TABLES,SIGNATURES`. Without it, this is `TABLES` and `FORMS`. AWS asks a different price for each of them.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:askDocument")
    .setBody(constant(AnalyzeDocumentRequest.builder()
        .document(d -> d.s3Object(s -> s.bucket("my-scans").name("order.png")))
        .featureTypes(FeatureType.QUERIES)
        .queriesConfig(q -> q.queries(Query.builder()
            .text("What is the order number?").build()))
        .build()))
    .to("aws2-textract:scans?operation=analyzeDocument&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Textract endpoint is configured using URI syntax:

```
aws2-textract:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the document comes from the message body or from S3. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsTextractOperation header replaces this option.

Enum values:

-   detectDocumentText
    
-   analyzeDocument
    
-   analyzeExpense
    
-   startDocumentTextDetection
    
-   startDocumentAnalysis
    
-   startExpenseAnalysis
    
-   getDocumentTextDetection
    
-   getDocumentAnalysis
    
-   getExpenseAnalysis
    





 | detectDocumentText | Textract2Operations |
| **overrideEndpoint** (producer) | Whether the Textract client sends the requests to the URI of the uriEndpointOverride option instead of the Textract endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DetectDocumentTextRequest for detectDocumentText or a GetDocumentAnalysisRequest for getDocumentAnalysis. If true, the producer sends that request as it is, without the S3 options or the headers (the start operations still set the CamelAwsTextractJobId header), and a body of another type fails. If false, the producer builds the request from the options, the headers and the body. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of Amazon Textract, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable. An S3 document must be in a bucket of this region.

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
| **s3Bucket** (producer) | The name of the S3 bucket of the document. When the bucket and the object (the s3Object option) are both known, the operation reads the document from that S3 object instead of the message body; the start operations need them. This option takes precedence over the CamelAwsTextractS3Bucket header. The bucket must be in the region of Amazon Textract. |  | String |
| **s3Object** (producer) | The name (key) of the S3 object of the document in the bucket of the s3Bucket option, for example invoices/invoice-1.pdf. This option takes precedence over the CamelAwsTextractS3Object header. |  | String |
| **s3ObjectVersion** (producer) | The version of the S3 object of the document, for a bucket with versioning enabled. If not set, the current version is read. It is used only when the document is an S3 object, and takes precedence over the CamelAwsTextractS3ObjectVersion header. |  | String |
| **uriEndpointOverride** (producer) | The URI that the Textract client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **textractClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.textract.TextractClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | TextractClient |
| **proxyHost** (proxy) | The host name of the proxy that the Textract client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the Textract client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the Textract client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless textractClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless textractClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the Textract client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-textract.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Textract2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsTextractOperation header replaces this option.

Enum values:

-   detectDocumentText
    
-   analyzeDocument
    
-   analyzeExpense
    
-   startDocumentTextDetection
    
-   startDocumentAnalysis
    
-   startExpenseAnalysis
    
-   getDocumentTextDetection
    
-   getDocumentAnalysis
    
-   getExpenseAnalysis
    





 | detectDocumentText | Textract2Operations |
| **overrideEndpoint** (producer) | Whether the Textract client sends the requests to the URI of the uriEndpointOverride option instead of the Textract endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DetectDocumentTextRequest for detectDocumentText or a GetDocumentAnalysisRequest for getDocumentAnalysis. If true, the producer sends that request as it is, without the S3 options or the headers (the start operations still set the CamelAwsTextractJobId header), and a body of another type fails. If false, the producer builds the request from the options, the headers and the body. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of Amazon Textract, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable. An S3 document must be in a bucket of this region.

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
| **s3Bucket** (producer) | The name of the S3 bucket of the document. When the bucket and the object (the s3Object option) are both known, the operation reads the document from that S3 object instead of the message body; the start operations need them. This option takes precedence over the CamelAwsTextractS3Bucket header. The bucket must be in the region of Amazon Textract. |  | String |
| **s3Object** (producer) | The name (key) of the S3 object of the document in the bucket of the s3Bucket option, for example invoices/invoice-1.pdf. This option takes precedence over the CamelAwsTextractS3Object header. |  | String |
| **s3ObjectVersion** (producer) | The version of the S3 object of the document, for a bucket with versioning enabled. If not set, the current version is read. It is used only when the document is an S3 object, and takes precedence over the CamelAwsTextractS3ObjectVersion header. |  | String |
| **uriEndpointOverride** (producer) | The URI that the Textract client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **textractClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.textract.TextractClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | TextractClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the Textract client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the Textract client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the Textract client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless textractClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless textractClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the Textract client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Textract component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsTextractOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#OPERATION) | 
The operation to perform. It replaces the operation option.

Enum values:

-   detectDocumentText
    
-   analyzeDocument
    
-   analyzeExpense
    
-   startDocumentTextDetection
    
-   startDocumentAnalysis
    
-   startExpenseAnalysis
    
-   getDocumentTextDetection
    
-   getDocumentAnalysis
    
-   getExpenseAnalysis
    





 |  | Textract2Operations |
| **CamelAwsTextractS3Bucket** (producer) Constant: [`S3_BUCKET`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#S3_BUCKET) | The name of the S3 bucket of the document, used only when the s3Bucket option is not set. When the bucket and the object are both known, the operation reads the document from that S3 object instead of the message body. Not used with pojoRequest. |  | String |
| **CamelAwsTextractS3Object** (producer) Constant: [`S3_OBJECT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#S3_OBJECT) | The name (key) of the S3 object of the document, used only when the s3Object option is not set. Not used with pojoRequest. |  | String |
| **CamelAwsTextractS3ObjectVersion** (producer) Constant: [`S3_OBJECT_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#S3_OBJECT_VERSION) | The version of the S3 object of the document, used only when the s3ObjectVersion option is not set and the document is an S3 object. Not used with pojoRequest. |  | String |
| **CamelAwsTextractJobId** (producer) Constant: [`JOB_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#JOB_ID) | The ID of the job of an asynchronous operation. The startDocumentTextDetection, startDocumentAnalysis and startExpenseAnalysis operations set it to the job ID of the response. The getDocumentTextDetection, getDocumentAnalysis and getExpenseAnalysis operations read the job ID from it, or else from the body as text (not with pojoRequest). |  | String |
| **CamelAwsTextractMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#MAX_RESULTS) | The maximum number of results in one page of the getDocumentTextDetection, getDocumentAnalysis and getExpenseAnalysis operations. Amazon Textract returns at most 1000 (20 for getExpenseAnalysis), which is also its default. Not used with pojoRequest. |  | Integer |
| **CamelAwsTextractNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#NEXT_TOKEN) | The pagination token to get the next page of results of the getDocumentTextDetection, getDocumentAnalysis and getExpenseAnalysis operations: the nextToken of the previous response, which the producer does not copy into this header itself. Not used with pojoRequest. |  | String |
| **CamelAwsTextractFeatureTypes** (producer) Constant: [`FEATURE_TYPES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-textract/latest/org/apache/camel/component/aws2/textract/Textract2Constants.html#FEATURE_TYPES) | The feature types of the analyzeDocument and startDocumentAnalysis operations (TABLES, FORMS, QUERIES, SIGNATURES, LAYOUT): a list or array of FeatureType or String values, or a String with comma separated values. The String values are case-insensitive, and an unknown value fails. Without this header TABLES and FORMS are used. QUERIES also needs a QueriesConfig with the queries, which the producer does not set: send an AnalyzeDocumentRequest or a StartDocumentAnalysisRequest with pojoRequest for that. Not used with pojoRequest. |  | List |

## Message Body

The message body at each side of the AWS Textract component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The document of detectDocumentText, the default, analyzeDocument and analyzeExpense when no S3 object is named: an image or a PDF as bytes, a stream or a file; a Map, a List, a POJO or no body fails. The s3Bucket and s3Object options, or else the CamelAwsTextractS3Bucket and CamelAwsTextractS3Object headers, name an S3 object instead, and the start operations read only that. The get operations take the job id from the CamelAwsTextractJobId header, or else the body as text. With pojoRequest=true the request of the AWS SDK for the operation, such as a DetectDocumentTextRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the DetectDocumentTextResponse of detectDocumentText, the default, whose blocks hold the lines and the words found. The start operations give the response with the job id, and set the CamelAwsTextractJobId header to it for the get operations. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).