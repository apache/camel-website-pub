# AWS Security Token Service (STS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get temporary credentials for AWS in a route, to pass them on or to use them yourself.

> **Tip**
> To let Camel itself work with a role, you do not need this component. See [Login](aws-summary.md#_login).

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-sts.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-sts.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run aws sts` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-sts</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-sts-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-sts</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-sts` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (13) | [Message Body](#_generated_body)

## Example

This route gets credentials for the role `partner-upload` that work for 15 minutes:

**Java**

```java
from("direct:credentials")
    .setHeader("CamelAwsStsRoleArn", constant("arn:aws:iam::123456789012:role/partner-upload"))
    .setHeader("CamelAwsStsRoleSessionName", simple("partner-${header.partnerId}"))
    .setHeader("CamelAwsStsAssumeRoleDurationSeconds", constant("900"))
    .to("aws2-sts:partners?operation=assumeRole")
    .log("Valid until ${header.CamelAwsStsExpiration}");
```

**XML**

```xml
<route>
  <from uri="direct:credentials"/>
  <setHeader name="CamelAwsStsRoleArn">
    <constant>arn:aws:iam::123456789012:role/partner-upload</constant>
  </setHeader>
  <setHeader name="CamelAwsStsRoleSessionName">
    <simple>partner-${header.partnerId}</simple>
  </setHeader>
  <setHeader name="CamelAwsStsAssumeRoleDurationSeconds">
    <constant>900</constant>
  </setHeader>
  <to uri="aws2-sts:partners?operation=assumeRole"/>
  <log message="Valid until ${header.CamelAwsStsExpiration}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:credentials
      steps:
        - setHeader:
            name: CamelAwsStsRoleArn
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:role/partner-upload"
        - setHeader:
            name: CamelAwsStsRoleSessionName
            expression:
              simple:
                expression: "partner-${header.partnerId}"
        - setHeader:
            name: CamelAwsStsAssumeRoleDurationSeconds
            expression:
              constant:
                expression: "900"
        - to:
            uri: aws2-sts:partners
            parameters:
              operation: assumeRole
        - log:
            message: "Valid until ${header.CamelAwsStsExpiration}"
```

The session name is a text of your choice. It shows up in the logs of AWS, so use something that says who it is for. The word `partners` after the colon is only a label.

### Use the Credentials

The body is the response of AWS. The credentials have three parts, and you need all of them:

 
| Simple | What it is |
| --- | --- |
| `${body.credentials.accessKeyId}` | The access key. Also in the header `CamelAwsStsAccessKeyId` |
| `${body.credentials.secretAccessKey}` | The secret key |
| `${body.credentials.sessionToken}` | The session token |
| `${body.credentials.expiration}` | When they end. Also in the header `CamelAwsStsExpiration` |
> **Caution**
> The secret key and the token are only in the body, so that they do not get into a log by mistake. To keep them for later steps, put them into a [variable](../../manual/variables.md), and not into a header.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-sts.use-default-credentials-provider = true
camel.component.aws2-sts.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `sts:AssumeRole`.

The role must also allow your user or role in its trust policy.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsStsOperation`. Without it, the operation is `assumeRole`. The names of all headers start with `CamelAwsSts`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `assumeRole` | Credentials for a role | `RoleArn`, `RoleSessionName`, `AssumeRoleDurationSeconds` |
| `getSessionToken` | Credentials for your own user, such as after a login with a one-time code | `SerialNumber`, `TokenCode`, `DurationSeconds` |
| `getFederationToken` | Credentials for somebody who is not a user in AWS | `FederatedName`, `DurationSeconds` |

-   **`assumeRole`** gives an hour by default. The role says what the longest time is.
    
-   **The other two** give 12 hours by default, and you can set from 900 to 129600 seconds. They work only when Camel logs in with the access key of a user, and not with a role.
    

### With a One-Time Code

When AWS asks your user for a code from a device, send the device and the code:

**Java**

```java
from("direct:withCode")
    .setHeader("CamelAwsStsSerialNumber", constant("arn:aws:iam::123456789012:mfa/anna"))
    .setHeader("CamelAwsStsTokenCode", simple("${header.code}"))
    .to("aws2-sts:login?operation=getSessionToken");
```

**XML**

```xml
<route>
  <from uri="direct:withCode"/>
  <setHeader name="CamelAwsStsSerialNumber">
    <constant>arn:aws:iam::123456789012:mfa/anna</constant>
  </setHeader>
  <setHeader name="CamelAwsStsTokenCode">
    <simple>${header.code}</simple>
  </setHeader>
  <to uri="aws2-sts:login?operation=getSessionToken"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:withCode
      steps:
        - setHeader:
            name: CamelAwsStsSerialNumber
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:mfa/anna"
        - setHeader:
            name: CamelAwsStsTokenCode
            expression:
              simple:
                expression: "${header.code}"
        - to:
            uri: aws2-sts:login
            parameters:
              operation: getSessionToken
```

You need both headers. A code works only once, and only for a short time, so it must come with the message.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:readOnly")
    .setBody(constant(AssumeRoleRequest.builder()
        .roleArn("arn:aws:iam::123456789012:role/partner-upload")
        .roleSessionName("partner")
        .policyArns(p -> p.arn("arn:aws:iam::aws:policy/ReadOnlyAccess"))
        .build()))
    .to("aws2-sts:partners?operation=assumeRole&pojoRequest=true");
```

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws sts --background
```

Tell Camel to use it:

```properties
camel.component.aws2-sts.access-key = accesskey
camel.component.aws2-sts.secret-key = secretkey
camel.component.aws2-sts.region = us-east-1
camel.component.aws2-sts.override-endpoint = true
camel.component.aws2-sts.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Security Token Service (STS) endpoint is configured using URI syntax:

```
aws2-sts:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to STS. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs: assumeRole, getSessionToken or getFederationToken. The CamelAwsStsOperation header replaces this option. STS accepts getSessionToken and getFederationToken only with the long-term credentials of an IAM user, not with temporary credentials such as those of an assumed role.

Enum values:

-   assumeRole
    
-   getSessionToken
    
-   getFederationToken
    





 | assumeRole | STS2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as an AssumeRoleRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, the producer sets no headers from the response, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the STS client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). The default aws-global sends the requests to the global endpoint sts.amazonaws.com, and another region ID to the regional endpoint of STS in that region, such as sts.eu-west-1.amazonaws.com. For the China and AWS GovCloud (US) partitions, use a region such as cn-north-1 or us-gov-west-1: the AWS SDK has no valid STS endpoint for aws-cn-global and aws-us-gov-global.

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
    





 | aws-global | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **stsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sts.StsClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | StsClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of STS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of STS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of STS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true; otherwise, unless the stsClient option is set, both keys are required. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true; otherwise, unless the stsClient option is set, both keys are required. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of STS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the accessKey and secretKey options. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-sts.`

All 18 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, with the options of the endpoint URI applied. |  | STS2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs: assumeRole, getSessionToken or getFederationToken. The CamelAwsStsOperation header replaces this option. STS accepts getSessionToken and getFederationToken only with the long-term credentials of an IAM user, not with temporary credentials such as those of an assumed role.

Enum values:

-   assumeRole
    
-   getSessionToken
    
-   getFederationToken
    





 | assumeRole | STS2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as an AssumeRoleRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, the producer sets no headers from the response, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the STS client, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). The default aws-global sends the requests to the global endpoint sts.amazonaws.com, and another region ID to the regional endpoint of STS in that region, such as sts.eu-west-1.amazonaws.com. For the China and AWS GovCloud (US) partitions, use a region such as cn-north-1 or us-gov-west-1: the AWS SDK has no valid STS endpoint for aws-cn-global and aws-us-gov-global.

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
    





 | aws-global | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **stsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sts.StsClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | StsClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of STS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of STS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of STS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true; otherwise, unless the stsClient option is set, both keys are required. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true; otherwise, unless the stsClient option is set, both keys are required. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of STS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the accessKey and secretKey options. | false | boolean |

## Message Headers

The AWS Security Token Service (STS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsStsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#OPERATION) | 
The operation to perform, which replaces the operation option: assumeRole, getSessionToken or getFederationToken.

Enum values:

-   assumeRole
    
-   getSessionToken
    
-   getFederationToken
    





 |  | STS2Operations |
| **CamelAwsStsRoleArn** (producer) Constant: [`ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#ROLE_ARN) | The Amazon Resource Name (ARN) of the role to assume, such as arn:aws:iam::123456789012:role/demo. The assumeRole operation requires it when pojoRequest is false. |  | String |
| **CamelAwsStsRoleSessionName** (producer) Constant: [`ROLE_SESSION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#ROLE_SESSION_NAME) | The role session name, an identifier of 2 to 64 characters for the assumed role session. It is part of the ARN of the assumed role user and appears in the AWS CloudTrail logs. The assumeRole operation requires it when pojoRequest is false. |  | String |
| **CamelAwsStsFederatedName** (producer) Constant: [`FEDERATED_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#FEDERATED_NAME) | The name of the federated user, 2 to 32 characters, such as Bob. The getFederationToken operation requires it when pojoRequest is false. The producer passes no session policy, and without one the federated user session has no permissions except those that resource-based policies grant to the federated user: to pass a policy, set pojoRequest and send a GetFederationTokenRequest. |  | String |
| **CamelAwsStsAssumeRoleDurationSeconds** (producer) Constant: [`ASSUME_ROLE_DURATION_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#ASSUME_ROLE_DURATION_SECONDS) | The duration, in seconds, of the role session of the assumeRole operation, from 900 up to the maximum session duration of the role (1 to 12 hours), and at most 3600 for role chaining. A higher value fails the operation. If not set, STS uses 3600 seconds. It is used only when pojoRequest is false. |  | Integer |
| **CamelAwsStsDurationSeconds** (getSessionToken getFederationToken) Constant: [`DURATION_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#DURATION_SECONDS) | The duration, in seconds, of the temporary credentials of the getSessionToken and getFederationToken operations: 900 to 129600 seconds for both, 43200 (12 hours) by default, and at most 3600 for the credentials of the account root user. The assumeRole operation uses CamelAwsStsAssumeRoleDurationSeconds instead. It is used only when pojoRequest is false. |  | Integer |
| **CamelAwsStsSerialNumber** (getSessionToken) Constant: [`SERIAL_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#SERIAL_NUMBER) | The identification number of the MFA device of the user, an ARN for a virtual device such as arn:aws:iam::123456789012:mfa/user, or the serial number of a hardware device. The getSessionToken operation requires it, together with CamelAwsStsTokenCode, when the policy of the user enforces MFA. It is used only when pojoRequest is false. |  | String |
| **CamelAwsStsTokenCode** (getSessionToken) Constant: [`TOKEN_CODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#TOKEN_CODE) | The one-time code of the MFA device named by CamelAwsStsSerialNumber, six digits. The getSessionToken operation requires it when the policy of the user enforces MFA. It is used only when pojoRequest is false. |  | String |
| **CamelAwsStsAccessKeyId** (assumeRole getSessionToken getFederationToken) Constant: [`ACCESS_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#ACCESS_KEY_ID) | The access key ID of the temporary credentials in the body. The producer sets it when pojoRequest is false. |  | String |
| **CamelAwsStsSecretKey** (assumeRole getSessionToken getFederationToken) Constant: [`SECRET_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#SECRET_KEY_ID) | **Deprecated** The temporary secret access key. Deprecation note: The producer no longer sets this header. Take the secret access key from the body, such as $\\{body.credentials().secretAccessKey()}. |  | String |
| **CamelAwsStsSessionToken** (assumeRole getSessionToken getFederationToken) Constant: [`SESSION_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#SESSION_TOKEN) | **Deprecated** The temporary session token. Deprecation note: The producer no longer sets this header. Take the session token from the body, such as $\\{body.credentials().sessionToken()}. |  | String |
| **CamelAwsStsExpiration** (assumeRole getSessionToken getFederationToken) Constant: [`EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#EXPIRATION) | The date and time at which the temporary credentials in the body expire. The producer sets it when pojoRequest is false. |  | Instant |
| **CamelAwsStsAssumedRoleArn** (assumeRole) Constant: [`ASSUMED_ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sts/latest/org/apache/camel/component/aws2/sts/STS2Constants.html#ASSUMED_ROLE_ARN) | The ARN of the assumed role user of the session, such as arn:aws:sts::123456789012:assumed-role/demo/my-session, made of the role name and the role session name. The producer sets it when pojoRequest is false. |  | String |

## Message Body

The message body at each side of the AWS Security Token Service (STS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: assumeRole takes the role from the CamelAwsStsRoleArn and CamelAwsStsRoleSessionName headers, and getFederationToken the name from CamelAwsStsFederatedName. With pojoRequest=true the request of the AWS SDK for the operation, such as an AssumeRoleRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the AssumeRoleResponse of assumeRole, the default, with the temporary credentials in credentials(). |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).