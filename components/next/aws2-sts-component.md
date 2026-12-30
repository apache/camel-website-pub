# AWS Security Token Service (STS)

**Since Camel 3.5**

**Only producer is supported**

The AWS2 STS component supports the assumeRole, getSessionToken and getFederationToken operations of [AWS STS](https://aws.amazon.com/sts/).

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon STS. More information is available at [Amazon STS](https://aws.amazon.com/sts/).

> **Note**
> The default region of the AWS2 STS component is aws-global, which sends the requests to the global endpoint `sts.amazonaws.com`. Set the `region` option, such as `eu-west-1`, to use the regional endpoint of STS in that region.

## URI Format

aws2-sts://label\[?options\]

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

The AWS Security Token Service (STS) component supports the following options which are listed below.

   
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

## Endpoint Options

The AWS Security Token Service (STS) endpoint is configured using URI syntax:

aws2-sts:label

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

Required STS component options

You have to provide the `stsClient` option (an `StsClient` in the Registry), your accessKey and secretKey, or set useDefaultCredentialsProvider or useProfileCredentialsProvider to true, to access the [Amazon STS](https://aws.amazon.com/sts/) service.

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

### STS Producer operations

Camel-AWS STS component provides the following operation on the producer side:

-   assumeRole
    
-   getSessionToken
    
-   getFederationToken
    

### The duration of the credentials

`assumeRole` takes its session length from `CamelAwsStsAssumeRoleDurationSeconds`. `getSessionToken` and `getFederationToken` take theirs from `CamelAwsStsDurationSeconds` (900 to 129600 seconds; without it STS uses its own default of 43200 seconds, 12 hours, for both). The credentials of the account root user are capped at 3600 seconds by STS. All three headers are used only when `pojoRequest` is false.

### Multi-factor authentication with getSessionToken

When the policy of the user enforces MFA, `getSessionToken` needs the device and a one-time code from it. Set both `CamelAwsStsSerialNumber` — the ARN of a virtual device such as `arn:aws:iam::123456789012:mfa/user`, or the serial number of a hardware one — and `CamelAwsStsTokenCode`. Setting only one of the two fails the exchange.

```java
from("direct:mfa")
    .setHeader(STS2Constants.SERIAL_NUMBER, constant("arn:aws:iam::123456789012:mfa/user"))
    .setHeader(STS2Constants.TOKEN_CODE, header("oneTimeCode"))
    .setHeader(STS2Constants.DURATION_SECONDS, constant(3600))
    .to("aws2-sts://test?operation=getSessionToken");
```

The one-time code is valid once and only for a short time, so read it from the message that carries it rather than storing it in the route.

### The temporary credentials

The body of the message is the response of the AWS SDK, such as an `AssumeRoleResponse`, and its `credentials()` hold the temporary credentials.

The producer also sets the `CamelAwsStsAccessKeyId` and `CamelAwsStsExpiration` headers, and for `assumeRole` the `CamelAwsStsAssumedRoleArn` header. It does not set headers with the secret access key and the session token: take them from the body, such as `${body.credentials().secretAccessKey()}` and `${body.credentials().sessionToken()}` with the [Simple](languages/simple-language.md) language. To keep them for later steps of the route, store them in a variable rather than in a header, as message headers are logged, traced and sent on by many producers.

## Examples

### Producer Examples

-   assumeRole: this operation will make an AWS user assume a different role temporary
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:assumeRole")
    .setHeader(STS2Constants.ROLE_ARN, constant("arn:123"))
    .setHeader(STS2Constants.ROLE_SESSION_NAME, constant("groot"))
    .to("aws2-sts://test?stsClient=#amazonSTSClient&operation=assumeRole");
```

```xml
<route>
    <from uri="direct:assumeRole"/>
    <setHeader name="CamelAwsStsRoleArn">
        <constant>arn:123</constant>
    </setHeader>
    <setHeader name="CamelAwsStsRoleSessionName">
        <constant>groot</constant>
    </setHeader>
    <to uri="aws2-sts://test?stsClient=#amazonSTSClient&amp;operation=assumeRole"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:assumeRole
      steps:
        - setHeader:
            name: CamelAwsStsRoleArn
            constant: "arn:123"
        - setHeader:
            name: CamelAwsStsRoleSessionName
            constant: groot
        - to:
            uri: aws2-sts://test
            parameters:
              stsClient: "#amazonSTSClient"
              operation: assumeRole
```

-   getSessionToken: this operation will return a temporary session token
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getSessionToken")
    .to("aws2-sts://test?stsClient=#amazonSTSClient&operation=getSessionToken");
```

```xml
<route>
  <from uri="direct:getSessionToken"/>
  <to uri="aws2-sts://test?stsClient=#amazonSTSClient&amp;operation=getSessionToken"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:getSessionToken
      steps:
        - to:
            uri: aws2-sts://test
            parameters:
              stsClient: "#amazonSTSClient"
              operation: getSessionToken
```

-   getFederationToken: this operation will return a temporary federation token
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getFederationToken")
    .setHeader(STS2Constants.FEDERATED_NAME, constant("federation-account"))
    .to("aws2-sts://test?stsClient=#amazonSTSClient&operation=getFederationToken");
```

```xml
<route>
    <from uri="direct:getFederationToken"/>
    <setHeader name="CamelAwsStsFederatedName">
        <constant>federation-account</constant>
    </setHeader>
    <to uri="aws2-sts://test?stsClient=#amazonSTSClient&amp;operation=getFederationToken"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:getFederationToken
      steps:
        - setHeader:
            name: CamelAwsStsFederatedName
            constant: federation-account
        - to:
            uri: aws2-sts://test
            parameters:
              stsClient: "#amazonSTSClient"
              operation: getFederationToken
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as the body. In AWS STS, as an example for Assume Role request, you can do something like:

_Java-only: using a POJO request body with the AWS SDK builder_

```java
from("direct:createUser")
     .setBody(AssumeRoleRequest.builder().roleArn("arn:123").roleSessionName("groot").build())
    .to("aws2-sts://test?stsClient=#amazonSTSClient&operation=assumeRole&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-sts</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.