# AWS Transcribe

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn speech into text with Amazon Transcribe. The sound or video file must be in S3.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-transcribe.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken), [`proxyPassword`](#_endpoint_query_option_proxyPassword), [`proxyUsername`](#_endpoint_query_option_proxyUsername)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run aws transcribe` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-transcribe</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-transcribe-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-transcribe` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (23) | [Message Headers](#_generated_headers) (23) | [Message Body](#_generated_body)

## Example

This route starts a job for a recording in S3:

**Java**

```java
from("direct:recording")
    .setHeader("CamelAwsTranscribeTranscriptionJobName", simple("call-${header.callId}"))
    .setHeader("CamelAwsTranscribeLanguageCode", constant("en-US"))
    .setHeader("CamelAwsTranscribeMediaUri",
        simple("s3://my-recordings/${header.callId}.mp3"))
    .to("aws2-transcribe:calls?operation=startTranscriptionJob")
    .log("The job is ${body.transcriptionJob.transcriptionJobStatusAsString}");
```

**XML**

```xml
<route>
  <from uri="direct:recording"/>
  <setHeader name="CamelAwsTranscribeTranscriptionJobName">
    <simple>call-${header.callId}</simple>
  </setHeader>
  <setHeader name="CamelAwsTranscribeLanguageCode">
    <constant>en-US</constant>
  </setHeader>
  <setHeader name="CamelAwsTranscribeMediaUri">
    <simple>s3://my-recordings/${header.callId}.mp3</simple>
  </setHeader>
  <to uri="aws2-transcribe:calls?operation=startTranscriptionJob"/>
  <log message="The job is ${body.transcriptionJob.transcriptionJobStatusAsString}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:recording
      steps:
        - setHeader:
            name: CamelAwsTranscribeTranscriptionJobName
            expression:
              simple:
                expression: "call-${header.callId}"
        - setHeader:
            name: CamelAwsTranscribeLanguageCode
            expression:
              constant:
                expression: en-US
        - setHeader:
            name: CamelAwsTranscribeMediaUri
            expression:
              simple:
                expression: "s3://my-recordings/${header.callId}.mp3"
        - to:
            uri: aws2-transcribe:calls
            parameters:
              operation: startTranscriptionJob
        - log:
            message: "The job is ${body.transcriptionJob.transcriptionJobStatusAsString}"
```

The job runs in the background, and the route goes on at once. The name of the job is your choice, and you can use it only once. The word `calls` after the colon is only a label.

## Get the Text

Ask for the job with its name until it is done:

**Java**

```java
from("direct:getText")
    .setHeader("CamelAwsTranscribeTranscriptionJobName", simple("call-${header.callId}"))
    .to("aws2-transcribe:calls?operation=getTranscriptionJob")
    .log("${body.transcriptionJob.transcriptionJobStatusAsString}"
        + " ${body.transcriptionJob?.transcript?.transcriptFileUri}");
```

**XML**

```xml
<route>
  <from uri="direct:getText"/>
  <setHeader name="CamelAwsTranscribeTranscriptionJobName">
    <simple>call-${header.callId}</simple>
  </setHeader>
  <to uri="aws2-transcribe:calls?operation=getTranscriptionJob"/>
  <log message="${body.transcriptionJob.transcriptionJobStatusAsString} ${body.transcriptionJob?.transcript?.transcriptFileUri}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getText
      steps:
        - setHeader:
            name: CamelAwsTranscribeTranscriptionJobName
            expression:
              simple:
                expression: "call-${header.callId}"
        - to:
            uri: aws2-transcribe:calls
            parameters:
              operation: getTranscriptionJob
        - log:
            message: "${body.transcriptionJob.transcriptionJobStatusAsString} ${body.transcriptionJob?.transcript?.transcriptFileUri}"
```

When the status is `COMPLETED`, the text is in a JSON file, and `transcriptFileUri` is the address to download it from. The address works only for some minutes, so get it when you need it. In the JSON, the text is in `results.transcripts[0].transcript`. When the status is `FAILED`, the reason is in `failureReason`.

To not ask again and again, let [AWS EventBridge](aws2-eventbridge-component.md) tell you. AWS sends an event with the type `Transcribe Job State Change` when a job is done.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-transcribe.use-default-credentials-provider = true
camel.component.aws2-transcribe.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `transcribe:StartTranscriptionJob` and `transcribe:GetTranscriptionJob`.

It also needs `s3:GetObject` for the recordings.

## All Operations

Set the operation with the option `operation`. This component has no header for it. The names of all headers start with `CamelAwsTranscribe`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| **Jobs** |
| `startTranscriptionJob` | Starts a job | `TranscriptionJobName`, `LanguageCode`, `MediaUri`, `MediaFormat` |
| `getTranscriptionJob`, `deleteTranscriptionJob` | Shows or deletes a job | `TranscriptionJobName` |
| `listTranscriptionJobs` | Lists the jobs | `Status`, `JobNameContains`, `MaxResults`, `NextToken` |
| **Words that Transcribe should know** |
| `createVocabulary`, `updateVocabulary` | Stores a list of words, such as the names of your products | `VocabularyName`, `LanguageCode`, `VocabularyPhrases`, `VocabularyFileUri` |
| `getVocabulary`, `deleteVocabulary` | Shows or deletes a list | `VocabularyName` |
| `listVocabularies` | Lists the lists | `MaxResults`, `NextToken` |
| **Words to hide** |
| `createVocabularyFilter`, `updateVocabularyFilter` | Stores a list of words that must not be in the text | `VocabularyFilterName`, `VocabularyPhrases` |
| `getVocabularyFilter`, `deleteVocabularyFilter` | Shows or deletes a list | `VocabularyFilterName` |
| `listVocabularyFilters` | Lists the lists | `MaxResults`, `NextToken` |
| **Your own language models** |
| `createLanguageModel` | Trains a model with your texts in S3 | `LanguageModelName`, `LanguageCode`, `BaseModelName`, `InputDataS3Uri`, `DataAccessRoleArn` |
| `describeLanguageModel`, `deleteLanguageModel` | Shows or deletes a model | `LanguageModelName` |
| `listLanguageModels` | Lists the models | `MaxResults`, `NextToken` |
| **Tags** |
| `tagResource` | Adds tags to a job, a list or a model | `ResourceArn`, `Tags` |
| `untagResource` | Removes tags | `ResourceArn`, `TagKeys` |
| `listTagsForResource` | Lists the tags | `ResourceArn` |

Recordings of doctors have operations of their own, such as `startMedicalTranscriptionJob`, `getMedicalTranscriptionJob` and `createMedicalVocabulary`. They use the headers `MedicalTranscriptionJobName`, `Specialty`, `Type` and `OutputBucketName`.

## Your Own Request

The headers above cannot use your word list in a job, or tell the speakers apart. For this, make the request with the AWS library, and set `pojoRequest=true`:

_Java-only: the request is an object of the AWS library_

```java
from("direct:meeting")
    .process(e -> e.getMessage().setBody(StartTranscriptionJobRequest.builder()
        .transcriptionJobName("meeting-" + e.getExchangeId())
        .identifyLanguage(true)
        .media(m -> m.mediaFileUri("s3://my-recordings/meeting.mp3"))
        .outputBucketName("my-texts")
        .settings(s -> s.showSpeakerLabels(true).maxSpeakerLabels(4))
        .build()))
    .to("aws2-transcribe:calls?operation=startTranscriptionJob"
        + "&pojoRequest=true");
```

With `outputBucketName`, AWS writes the text into your own bucket, where you can read it with [AWS S3](aws2-s3-component.md).

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Transcribe endpoint is configured using URI syntax:

```
aws2-transcribe:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the job, vocabulary, filter or model to act on is given in headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. It is required, as no header replaces it: a producer without an operation fails the exchange.

Enum values:

-   startTranscriptionJob
    
-   getTranscriptionJob
    
-   listTranscriptionJobs
    
-   deleteTranscriptionJob
    
-   createVocabulary
    
-   getVocabulary
    
-   listVocabularies
    
-   updateVocabulary
    
-   deleteVocabulary
    
-   createVocabularyFilter
    
-   getVocabularyFilter
    
-   listVocabularyFilters
    
-   updateVocabularyFilter
    
-   deleteVocabularyFilter
    
-   createLanguageModel
    
-   describeLanguageModel
    
-   listLanguageModels
    
-   deleteLanguageModel
    
-   createMedicalVocabulary
    
-   getMedicalVocabulary
    
-   listMedicalVocabularies
    
-   updateMedicalVocabulary
    
-   deleteMedicalVocabulary
    
-   startMedicalTranscriptionJob
    
-   getMedicalTranscriptionJob
    
-   listMedicalTranscriptionJobs
    
-   deleteMedicalTranscriptionJob
    
-   tagResource
    
-   untagResource
    
-   listTagsForResource
    





 |  | Transcribe2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a StartTranscriptionJobRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **protocol** (producer) | 

**Deprecated** This option has no effect: the Transcribe client uses HTTPS, or the scheme of uriEndpointOverride when overrideEndpoint is true. For the protocol of the proxy, use proxyProtocol. Deprecation note: Not used: nothing reads this option when the Transcribe client is built.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **proxyHost** (producer) | The host name of the proxy that the HTTP client of Amazon Transcribe connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (producer) | The port of the proxy that the HTTP client of Amazon Transcribe connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (producer) | 

The protocol that the HTTP client of Amazon Transcribe uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **region** (producer) | The AWS region of Amazon Transcribe, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the aws.region system property or the AWS\_REGION environment variable is used, and else the default region provider chain of the AWS SDK. |  | String |
| **transcribeClient** (producer) | To use a custom software.amazon.awssdk.services.transcribe.TranscribeClient. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close this client, but the component closes a client that is set on the component when the component stops. |  | TranscribeClient |
| **trustAllCertificates** (producer) | Whether the HTTP client of Amazon Transcribe trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (producer) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. If not set, the aws.accessKeyId system property or the AWS\_ACCESS\_KEY\_ID environment variable is used. It is required, unless transcribeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **proxyPassword** (security) | **Deprecated** This option has no effect: the Transcribe client that the component builds does not authenticate to the proxy. For a proxy that needs credentials, set a transcribeClient that is configured with them. Deprecation note: Not used: the Transcribe client does not authenticate to the proxy. |  | String |
| **proxyUsername** (security) | **Deprecated** This option has no effect: the Transcribe client that the component builds does not authenticate to the proxy. For a proxy that needs credentials, set a transcribeClient that is configured with them. Deprecation note: Not used: the Transcribe client does not authenticate to the proxy. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. If not set, the aws.secretKey system property or the AWS\_SECRET\_ACCESS\_KEY environment variable is used. It is required, unless transcribeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-transcribe.`

All 23 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | Transcribe2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. It is required, as no header replaces it: a producer without an operation fails the exchange.

Enum values:

-   startTranscriptionJob
    
-   getTranscriptionJob
    
-   listTranscriptionJobs
    
-   deleteTranscriptionJob
    
-   createVocabulary
    
-   getVocabulary
    
-   listVocabularies
    
-   updateVocabulary
    
-   deleteVocabulary
    
-   createVocabularyFilter
    
-   getVocabularyFilter
    
-   listVocabularyFilters
    
-   updateVocabularyFilter
    
-   deleteVocabularyFilter
    
-   createLanguageModel
    
-   describeLanguageModel
    
-   listLanguageModels
    
-   deleteLanguageModel
    
-   createMedicalVocabulary
    
-   getMedicalVocabulary
    
-   listMedicalVocabularies
    
-   updateMedicalVocabulary
    
-   deleteMedicalVocabulary
    
-   startMedicalTranscriptionJob
    
-   getMedicalTranscriptionJob
    
-   listMedicalTranscriptionJobs
    
-   deleteMedicalTranscriptionJob
    
-   tagResource
    
-   untagResource
    
-   listTagsForResource
    





 |  | Transcribe2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a StartTranscriptionJobRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **protocol** (producer) | 

**Deprecated** This option has no effect: the Transcribe client uses HTTPS, or the scheme of uriEndpointOverride when overrideEndpoint is true. For the protocol of the proxy, use proxyProtocol. Deprecation note: Not used: nothing reads this option when the Transcribe client is built.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **proxyHost** (producer) | The host name of the proxy that the HTTP client of Amazon Transcribe connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (producer) | The port of the proxy that the HTTP client of Amazon Transcribe connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (producer) | 

The protocol that the HTTP client of Amazon Transcribe uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **region** (producer) | The AWS region of Amazon Transcribe, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the aws.region system property or the AWS\_REGION environment variable is used, and else the default region provider chain of the AWS SDK. |  | String |
| **transcribeClient** (producer) | To use a custom software.amazon.awssdk.services.transcribe.TranscribeClient. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close this client, but the component closes a client that is set on the component when the component stops. |  | TranscribeClient |
| **trustAllCertificates** (producer) | Whether the HTTP client of Amazon Transcribe trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (producer) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. If not set, the aws.accessKeyId system property or the AWS\_ACCESS\_KEY\_ID environment variable is used. It is required, unless transcribeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **proxyPassword** (security) | **Deprecated** This option has no effect: the Transcribe client that the component builds does not authenticate to the proxy. For a proxy that needs credentials, set a transcribeClient that is configured with them. Deprecation note: Not used: the Transcribe client does not authenticate to the proxy. |  | String |
| **proxyUsername** (security) | **Deprecated** This option has no effect: the Transcribe client that the component builds does not authenticate to the proxy. For a proxy that needs credentials, set a transcribeClient that is configured with them. Deprecation note: Not used: the Transcribe client does not authenticate to the proxy. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. If not set, the aws.secretKey system property or the AWS\_SECRET\_ACCESS\_KEY environment variable is used. It is required, unless transcribeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |

## Message Headers

The AWS Transcribe component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsTranscribeTranscriptionJobName** (producer) Constant: [`TRANSCRIPTION_JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#TRANSCRIPTION_JOB_NAME) | The name of the transcription job, for startTranscriptionJob, getTranscriptionJob and deleteTranscriptionJob. It must be unique in the AWS account. |  | String |
| **CamelAwsTranscribeLanguageCode** (producer) Constant: [`LANGUAGE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#LANGUAGE_CODE) | The language code of the audio, such as en-US, for startTranscriptionJob, startMedicalTranscriptionJob, createVocabulary, updateVocabulary, createMedicalVocabulary, updateMedicalVocabulary, createVocabularyFilter and createLanguageModel. Medical transcription supports only en-US. |  | String |
| **CamelAwsTranscribeMediaFormat** (producer) Constant: [`MEDIA_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#MEDIA_FORMAT) | The format of the media file, such as mp3, wav or flac, for startTranscriptionJob and startMedicalTranscriptionJob. If not set, Amazon Transcribe detects the format. |  | String |
| **CamelAwsTranscribeMediaUri** (producer) Constant: [`MEDIA_URI`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#MEDIA_URI) | The S3 location of the media file to transcribe, such as s3://my-bucket/audio.mp3, for startTranscriptionJob and startMedicalTranscriptionJob. Amazon Transcribe reads the file from S3, so the message body is not used. |  | String |
| **CamelAwsTranscribeJobNameContains** (producer) Constant: [`JOB_NAME_CONTAINS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#JOB_NAME_CONTAINS) | A text that the names must contain, without regard to case, to filter the jobs of listTranscriptionJobs and listMedicalTranscriptionJobs, and the items of listVocabularies, listVocabularyFilters, listLanguageModels and listMedicalVocabularies. |  | String |
| **CamelAwsTranscribeStatus** (producer) Constant: [`STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#STATUS) | The status to filter the list by: a job status such as QUEUED, IN\_PROGRESS, FAILED or COMPLETED for listTranscriptionJobs and listMedicalTranscriptionJobs, a vocabulary state such as PENDING, READY or FAILED for listVocabularies and listMedicalVocabularies, or a model status such as IN\_PROGRESS, FAILED or COMPLETED for listLanguageModels. If not set, every status is listed. |  | String |
| **CamelAwsTranscribeVocabularyName** (producer) Constant: [`VOCABULARY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#VOCABULARY_NAME) | The name of the custom vocabulary, for createVocabulary, getVocabulary, updateVocabulary and deleteVocabulary, or of the custom medical vocabulary, for createMedicalVocabulary, getMedicalVocabulary, updateMedicalVocabulary and deleteMedicalVocabulary. The transcription jobs do not read it. |  | String |
| **CamelAwsTranscribeVocabularyFilterName** (producer) Constant: [`VOCABULARY_FILTER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#VOCABULARY_FILTER_NAME) | The name of the custom vocabulary filter, for createVocabularyFilter, getVocabularyFilter, updateVocabularyFilter and deleteVocabularyFilter. The transcription jobs do not read it. |  | String |
| **CamelAwsTranscribeVocabularyPhrases** (producer) Constant: [`VOCABULARY_PHRASES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#VOCABULARY_PHRASES) | The phrases of the custom vocabulary, for createVocabulary and updateVocabulary, or the words of the vocabulary filter, for createVocabularyFilter and updateVocabularyFilter, as a List of String, or as a String for a single phrase. Use it or the CamelAwsTranscribeVocabularyFileUri header, not both. |  | List |
| **CamelAwsTranscribeLanguageModelName** (producer) Constant: [`LANGUAGE_MODEL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#LANGUAGE_MODEL_NAME) | The name of the custom language model, for createLanguageModel, describeLanguageModel and deleteLanguageModel. The transcription jobs do not read it. |  | String |
| **CamelAwsTranscribeMedicalTranscriptionJobName** (producer) Constant: [`MEDICAL_TRANSCRIPTION_JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#MEDICAL_TRANSCRIPTION_JOB_NAME) | The name of the medical transcription job, for startMedicalTranscriptionJob, getMedicalTranscriptionJob and deleteMedicalTranscriptionJob. It must be unique in the AWS account. |  | String |
| **CamelAwsTranscribeResourceArn** (producer) Constant: [`RESOURCE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#RESOURCE_ARN) | The Amazon Resource Name (ARN) of the resource, such as a transcription job, a vocabulary or a language model, for tagResource, untagResource and listTagsForResource. |  | String |
| **CamelAwsTranscribeTags** (producer) Constant: [`TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#TAGS) | The tags that tagResource adds to the resource, as a Map of tag key to tag value. |  | Map |
| **CamelAwsTranscribeTagKeys** (producer) Constant: [`TAG_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#TAG_KEYS) | The keys of the tags that untagResource removes from the resource, as a List of String. |  | List |
| **CamelAwsTranscribeMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#MAX_RESULTS) | The maximum number of items in one page of the result, for listTranscriptionJobs, listVocabularies, listVocabularyFilters, listLanguageModels, listMedicalVocabularies and listMedicalTranscriptionJobs. If not set, Amazon Transcribe returns at most 5. |  | Integer |
| **CamelAwsTranscribeNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#NEXT_TOKEN) | The NextToken of the previous response of the same list operation, to get the next page, for listTranscriptionJobs, listVocabularies, listVocabularyFilters, listLanguageModels, listMedicalVocabularies and listMedicalTranscriptionJobs. |  | String |
| **CamelAwsTranscribeVocabularyFileUri** (producer) Constant: [`VOCABULARY_FILE_URI`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#VOCABULARY_FILE_URI) | The S3 location of the text file with the terms of the vocabulary, for createVocabulary, updateVocabulary, createMedicalVocabulary and updateMedicalVocabulary, or with the words of the filter, for createVocabularyFilter and updateVocabularyFilter. |  | String |
| **CamelAwsTranscribeBaseModelName** (producer) Constant: [`BASE_MODEL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#BASE_MODEL_NAME) | The base model of the custom language model, for createLanguageModel: NarrowBand for audio with a sample rate below 16,000 Hz, or WideBand for 16,000 Hz and above. |  | String |
| **CamelAwsTranscribeInputDataS3Uri** (producer) Constant: [`INPUT_DATA_S3_URI`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#INPUT_DATA_S3_URI) | The S3 location of the training data of the custom language model, for createLanguageModel. It is used together with the CamelAwsTranscribeDataAccessRoleArn header. |  | String |
| **CamelAwsTranscribeDataAccessRoleArn** (producer) Constant: [`DATA_ACCESS_ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#DATA_ACCESS_ROLE_ARN) | The ARN of the IAM role that Amazon Transcribe uses to read the training data, for createLanguageModel, or the file of the vocabulary filter, for createVocabularyFilter and updateVocabularyFilter. |  | String |
| **CamelAwsTranscribeOutputBucketName** (producer) Constant: [`OUTPUT_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#OUTPUT_BUCKET_NAME) | The S3 bucket that startMedicalTranscriptionJob writes the transcript to. startTranscriptionJob does not read it: Amazon Transcribe then keeps the transcript in a bucket of its own, at the URI that getTranscriptionJob gives. |  | String |
| **CamelAwsTranscribeSpecialty** (producer) Constant: [`SPECIALTY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#SPECIALTY) | The medical specialty of the audio, for startMedicalTranscriptionJob, such as PRIMARYCARE. |  | String |
| **CamelAwsTranscribeType** (producer) Constant: [`TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-transcribe/latest/org/apache/camel/component/aws2/transcribe/Transcribe2Constants.html#TYPE) | The type of the audio, for startMedicalTranscriptionJob: CONVERSATION for a conversation between people, or DICTATION for a single speaker. |  | String |

## Message Body

The message body at each side of the AWS Transcribe component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: AWS reads the audio from S3, at the URI in the CamelAwsTranscribeMediaUri header, and the other inputs come from headers too, such as the job name in CamelAwsTranscribeTranscriptionJobName. With pojoRequest=true the request of the AWS SDK for the operation, such as a StartTranscriptionJobRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the StartTranscriptionJobResponse of startTranscriptionJob. The transcript is not in the body: the job writes it to S3, at the URI that getTranscriptionJob gives. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).