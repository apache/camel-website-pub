# AWS Parameter Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Use the values in AWS Systems Manager Parameter Store as placeholders, such as addresses and passwords. You can also read and change them from a route.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws-parameter-store.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws ssm` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-parameter-store</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws-parameter-store-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws-parameter-store` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

## Use a Parameter

Most applications only need to read a parameter. For this, write a placeholder with `aws-parameterstore:` and the name of the parameter:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = eu-west-1

db.host = {{aws-parameterstore:/shop/db/host}}
db.port = {{aws-parameterstore:/shop/db/port:5432}}
db.password = {{aws-parameterstore:/shop/db/password}}
```

The name can have slashes, to keep the parameters of an application together. The text after the second colon is a default value, for when there is no such parameter. A placeholder works in your routes too.

A `SecureString`, which AWS keeps encrypted, is decrypted for you.

Your user or role needs the right `ssm:GetParameter`, and `kms:Decrypt` for a `SecureString` with a key of your own. This login, with `camel.vault.aws`, is only for the placeholders. The next sections need the one of the component.

Camel reads a parameter once, when it starts. It does not look for changes, as it can do for [AWS Secrets Manager](aws-secrets-manager-component.md). [Secrets and Vaults](../../manual/vaults.md) has the other ways to log in, and compares the vaults.

## Work with Parameters in a Route

This route reads all parameters under `/shop/db`:

**Java**

```java
from("direct:readAll")
    .setHeader("CamelAwsParameterStorePath", constant("/shop/db"))
    .to("aws-parameter-store:parameters?operation=getParametersByPath")
    .log("${body.parameters.size} parameters");
```

**XML**

```xml
<route>
  <from uri="direct:readAll"/>
  <setHeader name="CamelAwsParameterStorePath">
    <constant>/shop/db</constant>
  </setHeader>
  <to uri="aws-parameter-store:parameters?operation=getParametersByPath"/>
  <log message="${body.parameters.size} parameters"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:readAll
      steps:
        - setHeader:
            name: CamelAwsParameterStorePath
            expression:
              constant:
                expression: /shop/db
        - to:
            uri: aws-parameter-store:parameters
            parameters:
              operation: getParametersByPath
        - log:
            message: "${body.parameters.size} parameters"
```

The word `parameters` after the colon in the endpoint is only a label.

This one writes a password. The body is the value:

**Java**

```java
from("direct:savePassword")
    .setHeader("CamelAwsParameterStoreName", constant("/shop/db/password"))
    .setHeader("CamelAwsParameterStoreType", constant("SecureString"))
    .setHeader("CamelAwsParameterStoreOverwrite", constant("true"))
    .to("aws-parameter-store:parameters?operation=putParameter");
```

**XML**

```xml
<route>
  <from uri="direct:savePassword"/>
  <setHeader name="CamelAwsParameterStoreName">
    <constant>/shop/db/password</constant>
  </setHeader>
  <setHeader name="CamelAwsParameterStoreType">
    <constant>SecureString</constant>
  </setHeader>
  <setHeader name="CamelAwsParameterStoreOverwrite">
    <constant>true</constant>
  </setHeader>
  <to uri="aws-parameter-store:parameters?operation=putParameter"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:savePassword
      steps:
        - setHeader:
            name: CamelAwsParameterStoreName
            expression:
              constant:
                expression: /shop/db/password
        - setHeader:
            name: CamelAwsParameterStoreType
            expression:
              constant:
                expression: SecureString
        - setHeader:
            name: CamelAwsParameterStoreOverwrite
            expression:
              constant:
                expression: "true"
        - to:
            uri: aws-parameter-store:parameters
            parameters:
              operation: putParameter
```

Without the header `CamelAwsParameterStoreOverwrite`, the route fails when the parameter exists.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-parameter-store.use-default-credentials-provider = true
camel.component.aws-parameter-store.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `ssm:GetParametersByPath` and `ssm:PutParameter`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsParameterStoreOperation`. The names of all headers start with `CamelAwsParameterStore`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `getParameter` | Reads one parameter. The body is the value, as a text | `Name`, `WithDecryption` |
| `getParameters` | Reads up to 10 parameters | `Names`, `WithDecryption` |
| `getParametersByPath` | Reads the parameters under a path. See the note below | `Path`, `Recursive`, `WithDecryption`, `MaxResults` |
| `putParameter` | Creates a parameter, or changes it | `Name`, `Type`, `Overwrite`, `Description`, `Tier`, `KmsKeyId`, `Value` |
| `deleteParameter` | Deletes one parameter | `Name` |
| `deleteParameters` | Deletes up to 10 parameters | `Names` |
| `describeParameters` | Lists the parameters, without their values | `MaxResults` |
| `getParameterHistory` | Reads the older values of a parameter | `Name`, `WithDecryption`, `MaxResults` |
> **Warning**
> In a route, a `SecureString` comes **encrypted**, unless you set the header `CamelAwsParameterStoreWithDecryption` to `true`. Only the placeholder decrypts it by itself.

-   **Several names** go into one header with commas between them.
    
-   **After `getParameter`**, the body is the value. After the other operations, it is the response of AWS, such as with `${body.parameters}`.
    
-   **`getParametersByPath`** gives the parameters directly under the path. With the header `CamelAwsParameterStoreRecursive` set to `true`, it also gives those further down.
    
-   **A long list is cut off.** `getParametersByPath` gives at most 10 parameters in one call. To read the next page, use `pojoRequest=true`, and put the token of the last response into your request.
    

With `pojoRequest=true`, the body is a request that you have made with the AWS library, and Camel sends it as it is.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws ssm --background
```

For the placeholders, tell Camel to use it:

```properties
camel.vault.aws.accessKey = accesskey
camel.vault.aws.secretKey = secretkey
camel.vault.aws.region = us-east-1
camel.vault.aws.overrideEndpoint = true
camel.vault.aws.uriEndpointOverride = http://localhost:4566
```

For the routes, set the same for the component:

```properties
camel.component.aws-parameter-store.access-key = accesskey
camel.component.aws-parameter-store.secret-key = secretkey
camel.component.aws-parameter-store.region = us-east-1
camel.component.aws-parameter-store.override-endpoint = true
camel.component.aws-parameter-store.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Parameter Store endpoint is configured using URI syntax:

```
aws-parameter-store:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to Parameter Store. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsParameterStoreOperation header replaces this option.

Enum values:

-   getParameter
    
-   getParameters
    
-   getParametersByPath
    
-   putParameter
    
-   deleteParameter
    
-   deleteParameters
    
-   describeParameters
    
-   getParameterHistory
    





 |  | ParameterStoreOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a GetParameterRequest or a PutParameterRequest, which the producer sends as it is. The headers that give the input of the operation, such as CamelAwsParameterStoreName, are then not used, and a body of another type fails the exchange. Use it for request fields that have no header, such as the nextToken to read the next page of a result. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

The AWS region of Parameter Store, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). Parameters are stored per region. If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **ssmClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ssm.SsmClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | SsmClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of the SSM client connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of the SSM client connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of the SSM client uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. Creating the endpoint fails when neither accessKey and secretKey, nor the ssmClient option, nor one of the useDefaultCredentialsProvider, useProfileCredentialsProvider and useSessionCredentials options is set. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of the SSM client trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-parameter-store.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | ParameterStoreConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsParameterStoreOperation header replaces this option.

Enum values:

-   getParameter
    
-   getParameters
    
-   getParametersByPath
    
-   putParameter
    
-   deleteParameter
    
-   deleteParameters
    
-   describeParameters
    
-   getParameterHistory
    





 |  | ParameterStoreOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a GetParameterRequest or a PutParameterRequest, which the producer sends as it is. The headers that give the input of the operation, such as CamelAwsParameterStoreName, are then not used, and a body of another type fails the exchange. Use it for request fields that have no header, such as the nextToken to read the next page of a result. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

The AWS region of Parameter Store, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). Parameters are stored per region. If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **ssmClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ssm.SsmClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | SsmClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of the SSM client connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of the SSM client connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of the SSM client uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. Creating the endpoint fails when neither accessKey and secretKey, nor the ssmClient option, nor one of the useDefaultCredentialsProvider, useProfileCredentialsProvider and useSessionCredentials options is set. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of the SSM client trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Parameter Store component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsParameterStoreOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   getParameter
    
-   getParameters
    
-   getParametersByPath
    
-   putParameter
    
-   deleteParameter
    
-   deleteParameters
    
-   describeParameters
    
-   getParameterHistory
    





 |  | ParameterStoreOperations |
| **CamelAwsParameterStoreMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#MAX_RESULTS) | The maximum number of items in the response of getParametersByPath (1 to 10), describeParameters and getParameterHistory (1 to 50). Parameter Store can return fewer items and a nextToken in the response: the producer does not request the next pages. To read them, send the request with pojoRequest=true and the nextToken. |  | Integer |
| **CamelAwsParameterStoreName** (producer) Constant: [`PARAMETER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_NAME) | The name of the parameter, such as /myapp/config/endpoint, which getParameter, putParameter, deleteParameter and getParameterHistory require. getParameter and getParameterHistory also accept the ARN of the parameter, and getParameter a version or label selector after the name, such as /myapp/config/endpoint:3. |  | String |
| **CamelAwsParameterStoreNames** (producer) Constant: [`PARAMETER_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_NAMES) | The names of the parameters, separated by commas, which getParameters and deleteParameters require. Spaces around the names are trimmed and empty names are ignored. Parameter Store accepts at most 10 names in one request. The names that Parameter Store does not find or cannot use are listed in the invalidParameters() of the response. |  | String |
| **CamelAwsParameterStoreDescription** (producer) Constant: [`PARAMETER_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_DESCRIPTION) | The description of the parameter that putParameter creates or updates, of at most 1024 characters. |  | String |
| **CamelAwsParameterStoreValue** (producer) Constant: [`PARAMETER_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_VALUE) | The value of the parameter that putParameter creates or updates. If not set, the body is used as text. For a StringList parameter, the items are separated by commas. The value is limited to 4 KB in the Standard tier and to 8 KB in the Advanced tier. |  | String |
| **CamelAwsParameterStoreType** (producer) Constant: [`PARAMETER_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_TYPE) | The type of the parameter that putParameter creates: String, StringList or SecureString, in any case. Another value fails the exchange. Parameter Store requires it when it creates a parameter, and not when it updates one. |  | String |
| **CamelAwsParameterStorePath** (producer) Constant: [`PARAMETER_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_PATH) | The hierarchy whose parameters getParametersByPath returns, which it requires. It starts with a forward slash, such as /myapp/config, and does not include the last part of the parameter names. |  | String |
| **CamelAwsParameterStoreWithDecryption** (producer) Constant: [`WITH_DECRYPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#WITH_DECRYPTION) | Whether getParameter, getParameters, getParametersByPath and getParameterHistory return the values of SecureString parameters decrypted. If not set, Parameter Store returns them encrypted. It has no effect on String and StringList parameters. |  | Boolean |
| **CamelAwsParameterStoreRecursive** (producer) Constant: [`RECURSIVE`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#RECURSIVE) | Whether getParametersByPath returns the parameters of every level below the path, not only those directly below it. |  | Boolean |
| **CamelAwsParameterStoreOverwrite** (producer) Constant: [`OVERWRITE`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#OVERWRITE) | Whether putParameter replaces the value of a parameter that exists, as a new version of it. If not set, Parameter Store fails the request with ParameterAlreadyExists when the parameter exists. |  | Boolean |
| **CamelAwsParameterStoreVersion** (producer) Constant: [`PARAMETER_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_VERSION) | The version of the parameter, which the producer sets after getParameter (the version that was read) and putParameter (the version that was created). |  | Long |
| **CamelAwsParameterStoreKmsKeyId** (producer) Constant: [`KMS_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#KMS_KEY_ID) | The KMS key that putParameter uses to encrypt a SecureString parameter, as a key ID, a key ARN or an alias such as alias/my-key. If not set, Parameter Store uses the AWS managed key of the account for Parameter Store. |  | String |
| **CamelAwsParameterStoreTier** (producer) Constant: [`PARAMETER_TIER`](https://javadoc.io/doc/org.apache.camel/camel-aws-parameter-store/latest/org/apache/camel/component/aws/parameterstore/ParameterStoreConstants.html#PARAMETER_TIER) | The tier of the parameter that putParameter creates or updates: Standard, Advanced or Intelligent-Tiering, in any case. Another value fails the exchange. If not set, Parameter Store uses the default tier of the account, which is Standard unless it was changed. An Advanced parameter cannot be changed back to Standard. |  | String |

## Message Body

The message body at each side of the AWS Parameter Store component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used, except by putParameter when the CamelAwsParameterStoreValue header is not set: the value of the parameter as text. Bytes, a stream or a file are read as text, a Map or a POJO is stored as its toString(), so marshal it first, and no body fails. The other operations take their input from headers, such as CamelAwsParameterStoreName. With pojoRequest=true the request of the AWS SDK for the operation, such as a GetParameterRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | 

The value of the parameter as text for getParameter, with its version in the CamelAwsParameterStoreVersion header: a SecureString is decrypted only when the CamelAwsParameterStoreWithDecryption header is true. The response of the AWS SDK for the other operations, such as the GetParametersResponse of getParameters, whose invalidParameters() lists the names not found.

-   With `operation=getParameter`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).