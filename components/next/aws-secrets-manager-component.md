# AWS Secrets Manager

**Since Camel 3.9**

**Only producer is supported**

The AWS Secrets Manager component supports [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) service.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon Secrets Manager. More information is available at [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/).

## URI Format

aws-secrets-manager://label\[?options\]

You can append query options to the URI in the following format:

`?options=value&option2=value&…​`

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The AWS Secrets Manager component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **binaryPayload** (producer) | Whether the createSecret, updateSecret and putSecretValue operations store the bytes of the message body as the binary value of the secret (SecretBinary) instead of storing the body as text (SecretString). It does not change getSecret and batchGetSecret, which give a byte\[\] for a binary secret and a String for a string secret. | false | boolean |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | SecretsManagerConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsSecretsManagerOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listSecrets
    
-   createSecret
    
-   getSecret
    
-   batchGetSecret
    
-   describeSecret
    
-   deleteSecret
    
-   rotateSecret
    
-   updateSecret
    
-   restoreSecret
    
-   replicateSecretToRegions
    
-   putSecretValue
    





 |  | SecretsManagerOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateSecretRequest or a GetSecretValueRequest, which the producer sends as it is. The headers that give the input of the operation and the binaryPayload option are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

The AWS region of the Secrets Manager client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). When not set, the AWS SDK takes the region from its default region provider chain: the aws.region system property, the AWS\_REGION environment variable, the shared config file or the instance metadata.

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
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **secretsManagerClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.secretsmanager.SecretsManagerClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | SecretsManagerClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Secrets Manager connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Secrets Manager connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Secrets Manager uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Secrets Manager trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Endpoint Options

The AWS Secrets Manager endpoint is configured using URI syntax:

aws-secrets-manager:label

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to Secrets Manager: the secret to work on comes from the headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **binaryPayload** (producer) | Whether the createSecret, updateSecret and putSecretValue operations store the bytes of the message body as the binary value of the secret (SecretBinary) instead of storing the body as text (SecretString). It does not change getSecret and batchGetSecret, which give a byte\[\] for a binary secret and a String for a string secret. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsSecretsManagerOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listSecrets
    
-   createSecret
    
-   getSecret
    
-   batchGetSecret
    
-   describeSecret
    
-   deleteSecret
    
-   rotateSecret
    
-   updateSecret
    
-   restoreSecret
    
-   replicateSecretToRegions
    
-   putSecretValue
    





 |  | SecretsManagerOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateSecretRequest or a GetSecretValueRequest, which the producer sends as it is. The headers that give the input of the operation and the binaryPayload option are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

The AWS region of the Secrets Manager client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). When not set, the AWS SDK takes the region from its default region provider chain: the aws.region system property, the AWS\_REGION environment variable, the shared config file or the instance metadata.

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
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **secretsManagerClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.secretsmanager.SecretsManagerClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | SecretsManagerClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Secrets Manager connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Secrets Manager connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Secrets Manager uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Secrets Manager trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Secrets Manager component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsSecretsManagerOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#OPERATION) | 
The operation that the producer performs, as the name of one of the operations of the operation option, such as getSecret. It replaces the operation option.

Enum values:

-   listSecrets
    
-   createSecret
    
-   getSecret
    
-   batchGetSecret
    
-   describeSecret
    
-   deleteSecret
    
-   rotateSecret
    
-   updateSecret
    
-   restoreSecret
    
-   replicateSecretToRegions
    
-   putSecretValue
    





 |  | SecretsManagerOperations |
| **CamelAwsSecretsManagerMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#MAX_RESULTS) | The maximum number of secrets that listSecrets returns, from 1 to 100. The producer returns one page only: when there are more secrets, the CamelAwsSecretsManagerNextToken header has the token of the next page. |  | Integer |
| **CamelAwsSecretsManagerNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#NEXT_TOKEN) | The token of a page of listSecrets. listSecrets reads it to return that page instead of the first one, and sets it to the token of the next page, which has no value on the last page. |  | String |
| **CamelAwsSecretsManagerIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#IS_TRUNCATED) | Whether listSecrets has more secrets after the returned page, that is whether the CamelAwsSecretsManagerNextToken header has a value. The producer sets this header and does not read it. |  | Boolean |
| **CamelAwsSecretsManagerSecretName** (producer) Constant: [`SECRET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_NAME) | The name of the secret to create, required by createSecret. Secrets Manager accepts up to 512 characters in a name: ASCII letters, digits, the characters /\_+=.- and the at sign. |  | String |
| **CamelAwsSecretsManagerSecretDescription** (producer) Constant: [`SECRET_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_DESCRIPTION) | The description of the secret, for createSecret and updateSecret. updateSecret without a message body updates only the description. |  | String |
| **CamelAwsSecretsManagerSecretId** (producer) Constant: [`SECRET_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_ID) | The name or the ARN of the secret to work on, required by every operation but listSecrets, createSecret and batchGetSecret. |  | String |
| **CamelAwsSecretsManagerSecretIds** (producer) Constant: [`SECRET_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_IDS) | The names or ARNs of the secrets that batchGetSecret gets, as a Collection of String or as a String separated by commas, up to 20 secrets. Spaces around the names are removed. Required by batchGetSecret. |  | Collection |
| **CamelAwsSecretsManagerLambdaRotationFunctionArn** (producer) Constant: [`LAMBDA_ROTATION_FUNCTION_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#LAMBDA_ROTATION_FUNCTION_ARN) | The ARN of the Lambda function that rotates the secret, for rotateSecret. If not set, Secrets Manager rotates the secret with the rotation that is already configured on it, and fails when there is none. |  | String |
| **CamelAwsSecretsManagerSecretVersionId** (producer) Constant: [`SECRET_VERSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_VERSION_ID) | The version id of the secret value that getSecret returned. Without pojoRequest, getSecret gets the version with the AWSCURRENT staging label. The producer sets this header and does not read it. |  | String |
| **CamelAwsSecretsManagerSecretVersionIds** (producer) Constant: [`SECRET_VERSION_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_VERSION_IDS) | The version ids of the secret values that batchGetSecret returned, in the same order as the values in the message body. The producer sets this header and does not read it. |  | List |
| **CamelAwsSecretsManagerSecretReplicationRegions** (producer) Constant: [`SECRET_REPLICATION_REGIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_REPLICATION_REGIONS) | The AWS regions to replicate the secret to, as region IDs such as eu-west-1, as a Collection of String or as a String separated by commas. Spaces around the region IDs are removed. Required by replicateSecretToRegions. Each replica is encrypted with the AWS managed key aws/secretsmanager of its region. |  | Collection |
| **CamelAwsSecretsManagerSecretForceDeletion** (producer) Constant: [`SECRET_FORCE_DELETION`](https://javadoc.io/doc/org.apache.camel/camel-aws-secrets-manager/latest/org/apache/camel/component/aws/secretsmanager/SecretsManagerConstants.html#SECRET_FORCE_DELETION) | Whether deleteSecret deletes the secret at once, without a recovery window, so that it cannot be restored. If not true, Secrets Manager schedules the deletion after a recovery window of 30 days, during which restoreSecret can cancel it. A value other than true or false fails the exchange. |  | Boolean |

## Message Body

The message body at each side of the AWS Secrets Manager component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The value of the secret for createSecret, updateSecret and putSecretValue, as text: bytes, a stream or a file are read as text, a Map or a POJO is stored as its toString(), so marshal it first, and no body fails. The other operations take their input from headers. With binaryPayload=true the bytes of the body are stored as the binary of the secret. With pojoRequest=true the body is the request of the AWS SDK for the operation, such as a CreateSecretRequest.

-   With `operation=createSecret`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=updateSecret`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=putSecretValue`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `pojo` | 

The value of the secret as text for getSecret, with its version id in a header: unmarshal a JSON secret to read its fields. A byte\[\] for a binary secret, whatever binaryPayload says. A List of the values for batchGetSecret, each as for getSecret, and the response of the AWS SDK for the other operations, such as a CreateSecretResponse.

-   With `operation=getSecret`: `text` or `bytes`
    
-   With `operation=batchGetSecret`: `list` (`java.util.List<java.lang.Object>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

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

### Using AWS Secrets Manager Property Function

To use this function, you’ll need to provide credentials to AWS Secrets Manager Service as environment variables:

```bash
export CAMEL_VAULT_AWS_ACCESS_KEY=accessKey
export CAMEL_VAULT_AWS_SECRET_KEY=secretKey
export CAMEL_VAULT_AWS_REGION=region
```

You can also configure the credentials in the `application.properties` file such as:

```properties
camel.vault.aws.accessKey = accessKey
camel.vault.aws.secretKey = secretKey
camel.vault.aws.region = region
```

> **Note**
> if you’re running the application on a Kubernetes based cloud platform, you can initialize the environment variables from a Secret or Configmap to enhance security. You can also enhance security by [setting a Secret property placeholder](../../manual/using-propertyplaceholder.md#_resolving_property_placeholders_on_cloud) which will be initialized at application runtime only.

If you want instead to use the [AWS default credentials provider](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html), you’ll need to provide the following env variables:

```bash
export CAMEL_VAULT_AWS_USE_DEFAULT_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_REGION=region
```

You can also configure the credentials in the `application.properties` file such as:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = region
```

It is also possible to specify a particular profile name for accessing AWS Secrets Manager

```bash
export CAMEL_VAULT_AWS_USE_PROFILE_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_PROFILE_NAME=test-account
export CAMEL_VAULT_AWS_REGION=region
```

You can also configure the credentials in the `application.properties` file such as:

```properties
camel.vault.aws.profileCredentialsProvider = true
camel.vault.aws.profileName = test-account
camel.vault.aws.region = region
```

> **Note**
> `camel.vault.aws` configuration only applies to the AWS Secrets Manager properties function (E.g when resolving properties). When using the `operation` option to create, get, list secrets etc., you should provide the usual options for connecting to AWS Services.

At this point, you’ll be able to reference a property in the following way:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{aws:route}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <to uri="{{aws:route}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{aws:route}}"
```

Where route will be the name of the secret stored in the AWS Secrets Manager Service.

You could specify a default value in case the secret is not present on AWS Secret Manager:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{aws:route:default}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <to uri="{{aws:route:default}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{aws:route:default}}"
```

In this case, if the secret doesn’t exist, the property will fall back to "default" as value.

Also, you are able to get a particular field of the secret, if you have, for example, a secret named database of this form:

```bash
{
  "username": "admin",
  "password": "password123",
  "engine": "postgres",
  "host": "127.0.0.1",
  "port": "3128",
  "dbname": "db"
}
```

You’re able to do get single secret value in your route, like for example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log("Username is {{aws:database#username}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <log message="Username is {{aws:database#username}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{aws:database#username}}"
```

Or re-use the property as part of an endpoint.

You could specify a default value in case the particular field of secret is not present on AWS Secret Manager:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log("Username is {{aws:database#username:admin}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <log message="Username is {{aws:database#username:admin}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{aws:database#username:admin}}"
```

In this case, if the secret doesn’t exist or the secret exists, but the username field is not part of the secret, the property will fall back to "admin" as value.

There is also the syntax to get a particular version of the secret for both the approach, with field/default value specified or only with secret:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{aws:route@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <to uri="{{aws:route@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{aws:route@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"
```

This approach will return the RAW route secret with the version 'bf9b4f4b-8e63-43fd-a73c-3e2d3748b451'.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("{{aws:route:default@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <to uri="{{aws:route:default@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "{{aws:route:default@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"
```

This approach will return the route secret value with version 'bf9b4f4b-8e63-43fd-a73c-3e2d3748b451' or default value in case the secret doesn’t exist or the version doesn’t exist.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log("Username is {{aws:database#username:admin@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:start"/>
        <log message="Username is {{aws:database#username:admin@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{aws:database#username:admin@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}"
```

This approach will return the username field of the database secret with version 'bf9b4f4b-8e63-43fd-a73c-3e2d3748b451' or admin in case the secret doesn’t exist or the version doesn’t exist.

For the moment we are not considering the rotation function if any are applied, but it is in the work to be done.

The function reads the string of a secret. A binary secret is read as the UTF-8 text of its bytes, such as a secret created with `binaryPayload=true` from a text body.

The only requirement is adding the camel-aws-secrets-manager jar to your Camel application.

### Testing AWS Secrets Manager Property Function with Localstack

For testing purpose you might want to test the function on Localstack. To make this easier you can use the following two properties in combination with the others:

```properties
camel.vault.aws.overrideEndpoint = true
camel.vault.aws.uriEndpointOverride = <localstack_url>
```

With this you could be able to retrieve secret with the function directly from the Localstack instance.

### Automatic Camel context reloading on Secret Refresh

Being able to reload Camel context on a Secret Refresh could be done by specifying the usual credentials (the same used for AWS Secret Manager Property Function).

With Environment variables:

```bash
export CAMEL_VAULT_AWS_USE_DEFAULT_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_REGION=region
```

or as plain Camel main properties:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = region
```

Or by specifying accessKey/SecretKey and region, instead of using the default credentials provider chain.

To enable the automatic refresh, you’ll need additional properties to set:

```properties
camel.vault.aws.refreshEnabled=true
camel.vault.aws.refreshPeriod=60000
camel.vault.aws.secrets=Secret
camel.main.context-reload-enabled = true
```

where `camel.vault.aws.refreshEnabled` will enable the automatic context reload, `camel.vault.aws.refreshPeriod` is the interval of time between two different checks for update events and `camel.vault.aws.secrets` is a regex representing the secrets we want to track for updates.

Note that `camel.vault.aws.secrets` is not mandatory: if not specified the task responsible for checking updates events will take into accounts or the properties with an `aws:` prefix.

If the reload fails (for example a route cannot start because the system it connects to is briefly unreachable), a later check retries it up to `camel.vault.aws.refreshMaxReloadAttempts` times (10 by default). When the limit is reached, the current update is logged as a terminal failure and marked as seen, so later secret rotations can still trigger a reload. With SQS notifications, the message is deleted after a successful reload or when the current update reaches this terminal-failure limit.

### Automatic Camel context reloading on Secret Refresh with Eventbridge and AWS SQS Services

Another option is to use AWS EventBridge in conjunction with the AWS SQS service.

On the AWS side, the following resources need to be created:

-   an AWS Couldtrail trail
    
-   an AWS SQS Queue
    
-   an Eventbridge rule of the following kind
    

```json
{
  "source": ["aws.secretsmanager"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["secretsmanager.amazonaws.com"]
  }
}
```

This rule will make the event related to AWS Secrets Manager filtered

-   You need to set the a Rule target to the AWS SQS Queue for Eventbridge rule
    
-   You need to give permission to the Eventbrige rule, to write on the above SQS Queue. For doing this you’ll need to define a json file like this:
    

```json
{
    "Policy": "{\"Version\":\"2012-10-17\",\"Id\":\"<queue_arn>/SQSDefaultPolicy\",\"Statement\":[{\"Sid\": \"EventsToMyQueue\", \"Effect\": \"Allow\", \"Principal\": {\"Service\": \"events.amazonaws.com\"}, \"Action\": \"sqs:SendMessage\", \"Resource\": \"<queue_arn>\", \"Condition\": {\"ArnEquals\": {\"aws:SourceArn\": \"<eventbridge_rule_arn>\"}}}]}"
}
```

Change the values for queue\_arn and eventbridge\_rule\_arn, save the file with policy.json name and run the following command with AWS CLI

```bash
aws sqs set-queue-attributes --queue-url <queue_url> --attributes file://policy.json
```

where queue\_url is the AWS SQS Queue URL of the just created Queue.

Now you should be able to set up the configuration on the Camel side. To enable the SQS notification add the following properties:

```properties
camel.vault.aws.refreshEnabled=true
camel.vault.aws.refreshPeriod=60000
camel.vault.aws.secrets=Secret
camel.main.context-reload-enabled = true
camel.vault.aws.useSqsNotification=true
camel.vault.aws.sqsQueueUrl=<queue_url>
```

where queue\_url is the AWS SQS Queue URL of the just created Queue.

Whenever an event of PutSecretValue for the Secret named 'Secret' will happen, a message will be enqueued in the AWS SQS Queue and consumed on the Camel side and a context reload will be triggered.

The task polls the queue without waiting for messages (`WaitTimeSeconds` is 0, whatever the receive wait time set on the queue): it checks again after the refresh period.

> **Note**
> The refresh task runs on the thread that runs all the periodic tasks of the Camel context. So that an AWS service that does not answer cannot hold that thread, each call of the task to CloudTrail or SQS times out after 10 seconds (retries included), and the task tries again on its next run.

### Secrets Manager Producer operations

Camel-AWS-Secrets-manager component provides the following operation on the producer side:

-   listSecrets
    
-   createSecret
    
-   deleteSecret
    
-   describeSecret
    
-   rotateSecret
    
-   getSecret
    
-   batchGetSecret
    
-   updateSecret
    
-   replicateSecretToRegions
    
-   restoreSecret
    
-   putSecretValue
    

The `operation` option selects what to do (the `CamelAwsSecretsManagerOperation` header overrides it per message), and the secret to work on comes from a header: `CamelAwsSecretsManagerSecretName` when creating a secret, `CamelAwsSecretsManagerSecretId` (the name or the ARN) for the other operations. The path of the endpoint is a logical name for the client, not a secret. With `pojoRequest=true` the message body is the AWS SDK request object instead.

#### Creating a secret

The message body is the value of the secret, stored as the string of the secret. With `binaryPayload=true` the bytes of the message body are stored as the binary of the secret instead (a text body is stored as its bytes in the charset of the exchange, UTF-8 by default). The `updateSecret` and `putSecretValue` operations take the value the same way; `updateSecret` without a message body changes only the description from the `CamelAwsSecretsManagerSecretDescription` header, and does not create a new version of the secret value:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:createSecret")
    .setHeader(SecretsManagerConstants.SECRET_NAME, constant("database"))
    .setBody(constant("{\"username\":\"camel\",\"password\":\"secret\"}"))
    .to("aws-secrets-manager:secrets?operation=createSecret&region=eu-west-1&useDefaultCredentialsProvider=true");
```

```xml
<camelContext>
    <route>
        <from uri="direct:createSecret"/>
        <setHeader name="CamelAwsSecretsManagerSecretName">
            <constant>database</constant>
        </setHeader>
        <setBody>
            <constant>{"username":"camel","password":"secret"}</constant>
        </setBody>
        <to uri="aws-secrets-manager:secrets?operation=createSecret&amp;region=eu-west-1&amp;useDefaultCredentialsProvider=true"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:createSecret
      steps:
        - setHeader:
            name: CamelAwsSecretsManagerSecretName
            expression:
              constant:
                expression: database
        - setBody:
            expression:
              constant:
                expression: '{"username":"camel","password":"secret"}'
        - to:
            uri: aws-secrets-manager:secrets?operation=createSecret&region=eu-west-1&useDefaultCredentialsProvider=true
```

#### Getting a secret

The message body becomes the value of the secret, and the `CamelAwsSecretsManagerSecretVersionId` response header is set to the version id of the retrieved secret. The body is what the secret has, whatever the `binaryPayload` option says: a `String` for a string secret, and a `byte[]` for a binary secret.

The `batchGetSecret` operation gets the secrets of the `CamelAwsSecretsManagerSecretIds` header, a `Collection` of names or a comma separated `String`: the body is a `List` of their values (a `String` or a `byte[]` for each secret, as above), and the `CamelAwsSecretsManagerSecretVersionIds` header is the `List` of their version ids, in the same order. When a secret cannot be read, the exchange fails with a message that names the secret, the error code and the error message.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getSecret")
    .setHeader(SecretsManagerConstants.SECRET_ID, constant("database"))
    .to("aws-secrets-manager:secrets?operation=getSecret&region=eu-west-1&useDefaultCredentialsProvider=true")
    .log("The database secret is ${body}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:getSecret"/>
        <setHeader name="CamelAwsSecretsManagerSecretId">
            <constant>database</constant>
        </setHeader>
        <to uri="aws-secrets-manager:secrets?operation=getSecret&amp;region=eu-west-1&amp;useDefaultCredentialsProvider=true"/>
        <log message="The database secret is ${body}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:getSecret
      steps:
        - setHeader:
            name: CamelAwsSecretsManagerSecretId
            expression:
              constant:
                expression: database
        - to:
            uri: aws-secrets-manager:secrets?operation=getSecret&region=eu-west-1&useDefaultCredentialsProvider=true
        - log:
            message: "The database secret is ${body}"
```

#### Deleting a secret

The secret is scheduled for deletion with the default recovery window; the `CamelAwsSecretsManagerSecretForceDeletion` header set to `true` deletes it without a retention period:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:deleteSecret")
    .setHeader(SecretsManagerConstants.SECRET_ID, constant("database"))
    .to("aws-secrets-manager:secrets?operation=deleteSecret&region=eu-west-1&useDefaultCredentialsProvider=true");
```

```xml
<camelContext>
    <route>
        <from uri="direct:deleteSecret"/>
        <setHeader name="CamelAwsSecretsManagerSecretId">
            <constant>database</constant>
        </setHeader>
        <to uri="aws-secrets-manager:secrets?operation=deleteSecret&amp;region=eu-west-1&amp;useDefaultCredentialsProvider=true"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:deleteSecret
      steps:
        - setHeader:
            name: CamelAwsSecretsManagerSecretId
            expression:
              constant:
                expression: database
        - to:
            uri: aws-secrets-manager:secrets?operation=deleteSecret&region=eu-west-1&useDefaultCredentialsProvider=true
```

#### Listing the secrets

The message body becomes the `ListSecretsResponse` of the AWS SDK, with the list of the secrets in the region; the `CamelAwsSecretsManagerMaxResults` header limits how many are returned. The producer returns one page: when there are more secrets, the `CamelAwsSecretsManagerIsTruncated` header is `true` and the `CamelAwsSecretsManagerNextToken` header has the token of the next page; send the message again with that header to get the next page:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:listSecrets")
    .to("aws-secrets-manager:secrets?operation=listSecrets&region=eu-west-1&useDefaultCredentialsProvider=true")
    .log("The secrets are ${body}");
```

```xml
<camelContext>
    <route>
        <from uri="direct:listSecrets"/>
        <to uri="aws-secrets-manager:secrets?operation=listSecrets&amp;region=eu-west-1&amp;useDefaultCredentialsProvider=true"/>
        <log message="The secrets are ${body}"/>
    </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:listSecrets
      steps:
        - to:
            uri: aws-secrets-manager:secrets?operation=listSecrets&region=eu-west-1&useDefaultCredentialsProvider=true
        - log:
            message: "The secrets are ${body}"
```

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-secrets-manager</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.

### Using AWS Secrets Manager Property Function in Spring Boot for Early resolving properties

AWS Secrets Manager Spring Boot component starter offers the ability to early resolve properties, so the end user could resolve properties directly in the application.properties before both Spring Boot runtime and Camel context will start.

This could be accomplished in the following way. You should specified this property in your application.properties file:

```bash
camel.component.aws-secrets-manager.early-resolve-properties=true
```

This will enable the feature so you’ll be able to resolved properties, in your application.properties file, like:

```bash
foo = aws:database/prod#password
```