# AWS Key Management Service (KMS)

The AWS2 KMS component supports the ability to work with keys stored in [AWS KMS](https://aws.amazon.com/kms/) instances.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon KMS. More information is available at [Amazon KMS](https://aws.amazon.com/kms/).

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-kms.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-kms.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws kms` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-kms</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-kms-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-kms</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-kms` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
aws2-kms://label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (15) | [Message Body](#_generated_body)

Required KMS component options

You have to provide the amazonKmsClient in the Registry or your accessKey and secretKey to access the [Amazon KMS](https://aws.amazon.com/kms/) service.

## Usage

### Static credentials, Default Credential Provider and Profile Credentials Provider

You have the possibility of avoiding the usage of explicit static credentials by specifying the useDefaultCredentialsProvider option and set it to true.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretAccessKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You have also the possibility of using Profile Credentials Provider, by specifying the useProfileCredentialsProvider option to true and profileCredentialsName to the profile name.

Only one of static, default and profile credentials could be used at the same time.

For more information about this you can look at [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### KMS Producer operations

Camel-AWS KMS component provides the following operation on the producer side:

-   listKeys
    
-   createKey
    
-   disableKey
    
-   scheduleKeyDeletion
    
-   describeKey
    
-   enableKey
    
-   encrypt: encrypts the plaintext bytes in the body with the key of the `CamelAwsKMSKeyId` header. The optional `CamelAwsKMSEncryptionContext`, `CamelAwsKMSEncryptionAlgorithm` and `CamelAwsKMSGrantTokens` headers give the encryption context, algorithm and grant tokens. The body of the result is the `EncryptResponse`, whose ciphertext blob is the encrypted data.
    
-   decrypt: decrypts the ciphertext bytes in the body. The `CamelAwsKMSKeyId` header is optional, as KMS can tell the key from the ciphertext of a symmetric key. The encryption context header must hold the same context that encrypt used. The body of the result is the `DecryptResponse`, whose plaintext is the decrypted data: treat it as secret and do not log it.
    
-   generateDataKey: generates a data key for envelope encryption with the key of the `CamelAwsKMSKeyId` header. The `CamelAwsKMSDataKeySpec` header (`AES_128` or `AES_256`) or the `CamelAwsKMSNumberOfBytes` header gives its length. The body of the result is the `GenerateDataKeyResponse`, which holds the plaintext data key and its ciphertext: treat the plaintext as secret, use it to encrypt the data locally, store only the ciphertext, and do not log the plaintext.
    

The `operation` option is not required: the `CamelAwsKMSOperation` header can give the operation per message.

The producer has a health check that calls `listKeys` with a limit of 1. When producer health checks are enabled (`camel.health.producersEnabled=true`), the credentials need the `kms:ListKeys` permission, or the health check reports DOWN.

Encrypting and then decrypting needs a step in between, as the `EncryptResponse` body cannot go straight into decrypt: extract its ciphertext blob first, for example with the Simple expression `simple("${body.ciphertextBlob.asByteArray}")`.

_Java-only: encrypt, extract the ciphertext blob, then decrypt_

```java
from("direct:encrypt")
    .setHeader(KMS2Constants.KEY_ID, constant("123"))
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=encrypt")
    .setBody(simple("${body.ciphertextBlob.asByteArray}"))
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=decrypt");
```

## Examples

### Producer Examples

-   listKeys: this operation will list the available keys in KMS
    

**Java**

```java
from("direct:listKeys")
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=listKeys");
```

**XML**

```xml
<route>
  <from uri="direct:listKeys"/>
  <to uri="aws2-kms://test?kmsClient=#amazonKmsClient&amp;operation=listKeys"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listKeys
      steps:
        - to:
            uri: aws2-kms://test
            parameters:
              kmsClient: "#amazonKmsClient"
              operation: listKeys
```

-   createKey: this operation will create a key in KMS
    

**Java**

```java
from("direct:createKey")
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=createKey");
```

**XML**

```xml
<route>
  <from uri="direct:createKey"/>
  <to uri="aws2-kms://test?kmsClient=#amazonKmsClient&amp;operation=createKey"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createKey
      steps:
        - to:
            uri: aws2-kms://test
            parameters:
              kmsClient: "#amazonKmsClient"
              operation: createKey
```

-   disableKey: this operation will disable a key in KMS
    

**Java**

```java
from("direct:disableKey")
    .setHeader(KMS2Constants.KEY_ID, constant("123"))
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=disableKey");
```

**XML**

```xml
<route>
    <from uri="direct:disableKey"/>
    <setHeader name="CamelAwsKMSKeyId">
        <constant>123</constant>
    </setHeader>
    <to uri="aws2-kms://test?kmsClient=#amazonKmsClient&amp;operation=disableKey"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:disableKey
      steps:
        - setHeader:
            name: CamelAwsKMSKeyId
            expression:
              constant:
                expression: "123"
        - to:
            uri: aws2-kms://test
            parameters:
              kmsClient: "#amazonKmsClient"
              operation: disableKey
```

-   enableKey: this operation will enable a key in KMS
    

**Java**

```java
from("direct:enableKey")
    .setHeader(KMS2Constants.KEY_ID, constant("123"))
    .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=enableKey");
```

**XML**

```xml
<route>
    <from uri="direct:enableKey"/>
    <setHeader name="CamelAwsKMSKeyId">
        <constant>123</constant>
    </setHeader>
    <to uri="aws2-kms://test?kmsClient=#amazonKmsClient&amp;operation=enableKey"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:enableKey
      steps:
        - setHeader:
            name: CamelAwsKMSKeyId
            expression:
              constant:
                expression: "123"
        - to:
            uri: aws2-kms://test
            parameters:
              kmsClient: "#amazonKmsClient"
              operation: enableKey
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as the body. In AWS KMS there are multiple operations you can submit, as an example for List keys request, you can do something like:

_Java-only: using a POJO request body with the AWS SDK builder_

```java
from("direct:createUser")
     .setBody(ListKeysRequest.builder().limit(10).build())
     .to("aws2-kms://test?kmsClient=#amazonKmsClient&operation=listKeys&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Key Management Service (KMS) endpoint is configured using URI syntax:

```
aws2-kms:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to KMS. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsKMSOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listKeys
    
-   createKey
    
-   disableKey
    
-   scheduleKeyDeletion
    
-   describeKey
    
-   enableKey
    
-   encrypt
    
-   decrypt
    
-   generateDataKey
    





 |  | KMS2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateKeyRequest or a ScheduleKeyDeletionRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the KMS client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). When not set, the AWS SDK takes the region from its default region provider chain: the aws.region system property, the AWS\_REGION environment variable, the shared config file or the instance metadata.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **kmsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kms.KmsClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | KmsClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of KMS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of KMS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of KMS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of KMS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-kms.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | KMS2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsKMSOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listKeys
    
-   createKey
    
-   disableKey
    
-   scheduleKeyDeletion
    
-   describeKey
    
-   enableKey
    
-   encrypt
    
-   decrypt
    
-   generateDataKey
    





 |  | KMS2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateKeyRequest or a ScheduleKeyDeletionRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the KMS client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). When not set, the AWS SDK takes the region from its default region provider chain: the aws.region system property, the AWS\_REGION environment variable, the shared config file or the instance metadata.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **kmsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kms.KmsClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | KmsClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of KMS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of KMS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of KMS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of KMS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Key Management Service (KMS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsKMSOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listKeys
    
-   createKey
    
-   disableKey
    
-   scheduleKeyDeletion
    
-   describeKey
    
-   enableKey
    
-   encrypt
    
-   decrypt
    
-   generateDataKey
    





 |  | KMS2Operations |
| **CamelAwsKMSLimit** (producer) Constant: [`LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#LIMIT) | The maximum number of keys in one page of results of listKeys. KMS accepts 1 to 1000, returns at most 100 keys when not set, and can return fewer keys than the limit. |  | Integer |
| **CamelAwsKMSDescription** (producer) Constant: [`DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#DESCRIPTION) | The description of the KMS key that createKey creates. Do not put confidential data in it, as it can appear in plaintext in CloudTrail logs. createKey passes no other input, so KMS creates a symmetric encryption key (key spec SYMMETRIC\_DEFAULT, key usage ENCRYPT\_DECRYPT) with the default key policy. For other keys, use the pojoRequest option with a CreateKeyRequest. |  | String |
| **CamelAwsKMSKeyId** (producer) Constant: [`KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#KEY_ID) | The KMS key that disableKey, enableKey, scheduleKeyDeletion, describeKey, encrypt and generateDataKey act on, which they require, and that decrypt optionally accepts: its key ID or key ARN, and for describeKey, encrypt, decrypt and generateDataKey also an alias name, such as alias/ExampleAlias, or an alias ARN. decrypt does not require it, as KMS can tell the key from the ciphertext of a symmetric key. createKey and describeKey set it to the key ID of the key, scheduleKeyDeletion sets it to the key ARN, which KMS returns as the key ID, and encrypt, decrypt and generateDataKey overwrite it with the key ARN of the key they used. |  | String |
| **CamelAwsKMSPendingWindowInDays** (producer) Constant: [`PENDING_WINDOW_IN_DAYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#PENDING_WINDOW_IN_DAYS) | The waiting period, in days, after which KMS deletes the key that scheduleKeyDeletion schedules for deletion. KMS accepts 7 to 30, and uses 30 when not set. For a multi-Region primary key with replica keys, the period begins when its last replica key is deleted. |  | Integer |
| **CamelAwsKMSMarker** (listKeys) Constant: [`MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#MARKER) | The marker of the page of keys that listKeys returns, which is the marker of the next page that a previous truncated listKeys response gave. listKeys sets it to the marker of the next page, or to null when there are no more keys, so a following listKeys call with the same message gets the next page. |  | String |
| **CamelAwsKMSIsTruncated** (listKeys) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#IS_TRUNCATED) | Whether listKeys has more keys than it returned. When true, the CamelAwsKMSMarker header holds the marker of the next page. |  | Boolean |
| **CamelAwsKMSKeyArn** (createKey describeKey) Constant: [`KEY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#KEY_ARN) | The key ARN of the KMS key that createKey created or describeKey described. |  | String |
| **CamelAwsKMSKeyState** (createKey describeKey) Constant: [`KEY_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#KEY_STATE) | The key state of the KMS key that createKey created or describeKey described, such as Enabled, Disabled, PendingDeletion or PendingImport. |  | String |
| **CamelAwsKMSDeletionDate** (scheduleKeyDeletion) Constant: [`DELETION_DATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#DELETION_DATE) | The date and time after which KMS deletes the key that scheduleKeyDeletion scheduled for deletion. It is null for a multi-Region primary key with replica keys, whose deletion date is not known until its last replica key is deleted. |  | Instant |
| **CamelAwsKMSEncryptionContext** (encrypt decrypt generateDataKey) Constant: [`ENCRYPTION_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#ENCRYPTION_CONTEXT) | The encryption context of encrypt, decrypt and generateDataKey, as a map of name to value. KMS binds it to the ciphertext as additional authenticated data: decrypt must give the same context that encrypt used, or it fails. Do not put confidential data in it, as it can appear in plaintext in CloudTrail logs. |  | Map |
| **CamelAwsKMSEncryptionAlgorithm** (encrypt decrypt) Constant: [`ENCRYPTION_ALGORITHM`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#ENCRYPTION_ALGORITHM) | The encryption algorithm of encrypt and decrypt, such as SYMMETRIC\_DEFAULT for a symmetric key, or an RSA or SM2 algorithm for an asymmetric key, which requires it. When not set, KMS uses SYMMETRIC\_DEFAULT, so it only works with a symmetric key. encrypt and decrypt set it to the algorithm that KMS used. |  | String |
| **CamelAwsKMSGrantTokens** (encrypt decrypt generateDataKey) Constant: [`GRANT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#GRANT_TOKENS) | The grant tokens of encrypt, decrypt and generateDataKey, as a list of tokens that a CreateGrant call returned. |  | List |
| **CamelAwsKMSDataKeySpec** (generateDataKey) Constant: [`DATA_KEY_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#DATA_KEY_SPEC) | The key spec of the data key that generateDataKey generates: AES\_128 or AES\_256. Set either this header or the CamelAwsKMSNumberOfBytes header, not both. When neither is set, the producer sets AES\_256, as KMS requires one of the two. |  | String |
| **CamelAwsKMSNumberOfBytes** (generateDataKey) Constant: [`NUMBER_OF_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kms/latest/org/apache/camel/component/aws2/kms/KMS2Constants.html#NUMBER_OF_BYTES) | The length, in bytes, of the data key that generateDataKey generates. Set either this header or the CamelAwsKMSDataKeySpec header, not both. |  | Integer |

## Message Body

The message body at each side of the AWS Key Management Service (KMS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
For encrypt, the plaintext bytes to encrypt, and for decrypt, the ciphertext bytes to decrypt. The other operations do not use the body: the key id and the other inputs come from headers, such as CamelAwsKMSKeyId. With pojoRequest=true the request of the AWS SDK for the operation, such as a ListKeysRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the CreateKeyResponse of createKey, which puts the id, the ARN and the state of the key in headers too. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).