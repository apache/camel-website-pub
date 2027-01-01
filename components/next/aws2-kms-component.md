# AWS Key Management Service (KMS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Encrypt and decrypt data with a key that never leaves AWS. You can also create and manage the keys.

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

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (15) | [Message Body](#_generated_body)

## Example

This route encrypts the files of a folder:

**Java**

```java
from("file:plain")
    .setHeader("CamelAwsKMSKeyId", constant("alias/orders"))
    .to("aws2-kms:keys?operation=encrypt")
    .setBody(simple("${body.ciphertextBlob.asByteArray}"))
    .to("file:encrypted");
```

**XML**

```xml
<route>
  <from uri="file:plain"/>
  <setHeader name="CamelAwsKMSKeyId">
    <constant>alias/orders</constant>
  </setHeader>
  <to uri="aws2-kms:keys?operation=encrypt"/>
  <setBody>
    <simple>${body.ciphertextBlob.asByteArray}</simple>
  </setBody>
  <to uri="file:encrypted"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:plain
      steps:
        - setHeader:
            name: CamelAwsKMSKeyId
            expression:
              constant:
                expression: alias/orders
        - to:
            uri: aws2-kms:keys
            parameters:
              operation: encrypt
        - setBody:
            expression:
              simple:
                expression: "${body.ciphertextBlob.asByteArray}"
        - to:
            uri: file:encrypted
```

And this one decrypts them:

**Java**

```java
from("file:encrypted")
    .to("aws2-kms:keys?operation=decrypt")
    .setBody(simple("${body.plaintext.asByteArray}"))
    .to("file:decrypted");
```

**XML**

```xml
<route>
  <from uri="file:encrypted"/>
  <to uri="aws2-kms:keys?operation=decrypt"/>
  <setBody>
    <simple>${body.plaintext.asByteArray}</simple>
  </setBody>
  <to uri="file:decrypted"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:encrypted
      steps:
        - to:
            uri: aws2-kms:keys
            parameters:
              operation: decrypt
        - setBody:
            expression:
              simple:
                expression: "${body.plaintext.asByteArray}"
        - to:
            uri: file:decrypted
```

The component gives you the response of AWS, so the `setBody` takes the bytes out of it. To decrypt, you do not need the key ID, as AWS finds it in the data.

The key can be an ID, an ARN, or an alias as here. The word `keys` after the colon is only a label.

> **Important**
> AWS encrypts at most **4 KB** in this way. For more, see [More Than 4 KB](#_more_than_4_kb).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-kms.use-default-credentials-provider = true
camel.component.aws2-kms.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `kms:Encrypt` and `kms:Decrypt`, for this key.

## More Than 4 KB

Let AWS make a data key. You encrypt the data with it on your side, and store the encrypted key next to the data:

-   Call `operation=generateDataKey`, with the header `CamelAwsKMSDataKeySpec` set to `AES_256`.
    
-   `${body.plaintext.asByteArray}` is the key. Encrypt the data with it, such as with the [Crypto](dataformats/crypto-dataformat.md) data format. Do not log it or store it.
    
-   `${body.ciphertextBlob.asByteArray}` is the same key, encrypted. Store it with the data. To read the data later, decrypt this key first.
    

When you store the data in S3, you do not need this, as [S3](aws2-s3-component.md) can encrypt each object with your key.

### Bind the Data to Something

With the header `CamelAwsKMSEncryptionContext`, a `Map` of texts such as the number of the order, you get the data back only with the same map. It is not secret, and AWS writes it to its log.

For a key with a public and a private part, set the header `CamelAwsKMSEncryptionAlgorithm`, and the header `CamelAwsKMSKeyId` also to decrypt.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsKMSOperation`. The names of all headers start with `CamelAwsKMS`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `encrypt` | Encrypts the body | `KeyId`, `EncryptionContext`, `EncryptionAlgorithm`, `GrantTokens` |
| `decrypt` | Decrypts the body | `EncryptionContext`, `KeyId`, `EncryptionAlgorithm`, `GrantTokens` |
| `generateDataKey` | Makes a data key | `KeyId`, `DataKeySpec`, `NumberOfBytes`, `EncryptionContext`, `GrantTokens` |
| `createKey` | Creates a key. Afterwards, `KeyId` and `KeyArn` say which | `Description` |
| `describeKey` | Shows a key | `KeyId` |
| `listKeys` | Lists the keys. When `IsTruncated` is `true`, call it again for the next page | `Limit`, `Marker` |
| `enableKey`, `disableKey` | Turns a key on or off | `KeyId` |
| `scheduleKeyDeletion` | Deletes a key after some days. **Nobody can read the data after that** | `KeyId`, `PendingWindowInDays` |

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:someKeys")
    .setBody(constant(ListKeysRequest.builder().limit(10).build()))
    .to("aws2-kms:keys?operation=listKeys&pojoRequest=true")
    .log("${body.keys.size} keys");
```

> **Note**
> With `camel.health.producers-enabled = true`, the health check needs the right `kms:ListKeys`. Without it, the check is down.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws kms --background
```

Tell Camel to use it:

```properties
camel.component.aws2-kms.access-key = accesskey
camel.component.aws2-kms.secret-key = secretkey
camel.component.aws2-kms.region = us-east-1
camel.component.aws2-kms.override-endpoint = true
camel.component.aws2-kms.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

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