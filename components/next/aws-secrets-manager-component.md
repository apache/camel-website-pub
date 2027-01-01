# AWS Secrets Manager

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Use the secrets in AWS Secrets Manager as placeholders, such as for the password of a database. You can also create, read and change secrets from a route.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.9
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws-secrets-manager.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws-secrets-manager.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws secrets-manager` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-secrets-manager</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws-secrets-manager-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws-secrets-manager</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws-secrets-manager` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (20) | [Component Options](#_generated_component) (23) | [Message Headers](#_generated_headers) (13) | [Message Body](#_generated_body)

## Use a Secret

Most applications only need to read a secret. For this, write a placeholder with `aws:` and the name of the secret, and no route has to do anything:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = eu-west-1

db.user = {{aws:orders-db#username}}
db.password = {{aws:orders-db#password}}
```

The secret `orders-db` is JSON here, and the name of the field is after the `#`. Without the `#`, you get the whole secret. A placeholder works in your routes too.

To keep an old version, put its ID at the end, such as `{{aws:orders-db#password@bf9b4f4b-8e63-43fd-a73c-3e2d3748b451}}`.

Your user or role needs the right `secretsmanager:GetSecretValue`. This login, with `camel.vault.aws`, is only for the placeholders. The next sections need the one of the component.

[Secrets and Vaults](../../manual/vaults.md) has the rest: a login with a key or a profile, default values, and what happens when AWS does not answer.

With Spring Boot, set `camel.component.aws-secrets-manager.early-resolve-properties=true` to use secrets also for the settings of Spring Boot itself, such as `spring.datasource.password`.

## When a Secret Changes

Camel reads a secret once, when it starts. To get the new value when somebody changes it, or when AWS rotates it, let Camel look for changes:

```properties
camel.vault.aws.refreshEnabled = true
camel.vault.aws.refreshPeriod = 60000
```

Camel then asks CloudTrail every minute if one of your secrets has changed, and starts the routes again with the new value. Your user or role also needs the right `cloudtrail:LookupEvents`.

CloudTrail shows a change some minutes late. To know it sooner, let EventBridge send the changes to a queue. See [Read the changes from a queue](../../manual/vaults.md#_read_the_changes_from_a_queue), and [When a reload fails](../../manual/vaults.md#_when_a_reload_fails).

## Work with Secrets in a Route

This route reads a secret, when the name is only known while the route runs:

**Java**

```java
from("direct:readSecret")
    .setHeader("CamelAwsSecretsManagerSecretId", simple("${header.shop}-db"))
    .to("aws-secrets-manager:secrets?operation=getSecret")
    .unmarshal().json()
    .log("The user is ${body[username]}");
```

**XML**

```xml
<route>
  <from uri="direct:readSecret"/>
  <setHeader name="CamelAwsSecretsManagerSecretId">
    <simple>${header.shop}-db</simple>
  </setHeader>
  <to uri="aws-secrets-manager:secrets?operation=getSecret"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="The user is ${body[username]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:readSecret
      steps:
        - setHeader:
            name: CamelAwsSecretsManagerSecretId
            expression:
              simple:
                expression: "${header.shop}-db"
        - to:
            uri: aws-secrets-manager:secrets
            parameters:
              operation: getSecret
        - unmarshal:
            json: {}
        - log:
            message: "The user is ${body[username]}"
```

The body is the secret, as a text, or as bytes for a binary one. The word `secrets` after the colon is only a label.

> **Caution**
> The secret is now in your message. Do not log the body, and do not send it on.

This one creates a secret. The body is its value:

**Java**

```java
from("direct:createSecret")
    .setHeader("CamelAwsSecretsManagerSecretName", constant("hamburg-db"))
    .setBody(constant("{\"username\": \"shop\", \"password\": \"changeit\"}"))
    .to("aws-secrets-manager:secrets?operation=createSecret");
```

**XML**

```xml
<route>
  <from uri="direct:createSecret"/>
  <setHeader name="CamelAwsSecretsManagerSecretName">
    <constant>hamburg-db</constant>
  </setHeader>
  <setBody>
    <constant>{"username": "shop", "password": "changeit"}</constant>
  </setBody>
  <to uri="aws-secrets-manager:secrets?operation=createSecret"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createSecret
      steps:
        - setHeader:
            name: CamelAwsSecretsManagerSecretName
            expression:
              constant:
                expression: hamburg-db
        - setBody:
            expression:
              constant:
                expression: '{"username": "shop", "password": "changeit"}'
        - to:
            uri: aws-secrets-manager:secrets
            parameters:
              operation: createSecret
```

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-secrets-manager.use-default-credentials-provider = true
camel.component.aws-secrets-manager.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `secretsmanager:GetSecretValue` and `secretsmanager:CreateSecret`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsSecretsManagerOperation`. The names of all headers start with `CamelAwsSecretsManager`, which is left out here. `SecretId` is the name or the ARN of the secret.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `getSecret` | Reads a secret. `SecretVersionId` has the ID of its version afterwards | `SecretId` |
| `batchGetSecret` | Reads several secrets. The body is a list of them, in the same order. When one fails, the route fails | `SecretIds` |
| `listSecrets` | Lists the secrets, without their values | `MaxResults`, `NextToken` |
| `describeSecret` | Shows a secret without its value | `SecretId` |
| `createSecret` | Creates a secret from the body | `SecretName`, `SecretDescription` |
| `putSecretValue` | Gives a secret a new value from the body | `SecretId` |
| `updateSecret` | The same, and also changes the description. Without a body, it changes only the description | `SecretId`, `SecretDescription` |
| `rotateSecret` | Starts the rotation of a secret, with a Lambda function | `SecretId`, `LambdaRotationFunctionArn` |
| `replicateSecretToRegions` | Copies a secret to other regions | `SecretId`, `SecretReplicationRegions` |
| `deleteSecret` | See below | `SecretId`, `SecretForceDeletion` |
| `restoreSecret` | Brings a deleted secret back | `SecretId` |

-   **Several names** go into one header with commas between them, or as a list.
    
-   **A long list** comes in pages. When the header `CamelAwsSecretsManagerIsTruncated` is `true`, call it again, with the header `CamelAwsSecretsManagerNextToken` that the last call has set.
    
-   **For a binary secret**, set `binaryPayload=true`. The bytes of the body are then the secret.
    
-   **A deleted secret** can be restored for 30 days. With the header `CamelAwsSecretsManagerSecretForceDeletion` set to `true`, it is gone at once.
    

With `pojoRequest=true`, the body is a request that you have made with the AWS library, and Camel sends it as it is.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws secrets-manager --background
```

For the placeholders, tell Camel to use it:

```properties
camel.vault.aws.accessKey = accesskey
camel.vault.aws.secretKey = secretkey
camel.vault.aws.region = us-east-1
camel.vault.aws.overrideEndpoint = true
camel.vault.aws.uriEndpointOverride = http://localhost:4566
```

For the routes that work with secrets, set the same for the component:

```properties
camel.component.aws-secrets-manager.access-key = accesskey
camel.component.aws-secrets-manager.secret-key = secretkey
camel.component.aws-secrets-manager.region = us-east-1
camel.component.aws-secrets-manager.override-endpoint = true
camel.component.aws-secrets-manager.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Secrets Manager endpoint is configured using URI syntax:

```
aws-secrets-manager:label
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-secrets-manager.`

All 23 component options

   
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