# AWS Identity and Access Management (IAM)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Manage the users, groups, roles and policies of an AWS account from a route.

> **Tip**
> To run a route with a role, you do not need this component. See [Login](aws-summary.md#_login).

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-iam.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-iam.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws iam` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-iam</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-iam-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-iam</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-iam` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (30) | [Message Body](#_generated_body)

## Example

This route creates a user, and adds it to the group `developers`:

**Java**

```java
from("direct:newUser")
    .setHeader("CamelAwsIAMUsername", simple("${header.name}"))
    .to("aws2-iam:users?operation=createUser")
    .log("Created ${header.CamelAwsIAMUserArn}")
    .setHeader("CamelAwsIAMGroupName", constant("developers"))
    .to("aws2-iam:users?operation=addUserToGroup");
```

**XML**

```xml
<route>
  <from uri="direct:newUser"/>
  <setHeader name="CamelAwsIAMUsername">
    <simple>${header.name}</simple>
  </setHeader>
  <to uri="aws2-iam:users?operation=createUser"/>
  <log message="Created ${header.CamelAwsIAMUserArn}"/>
  <setHeader name="CamelAwsIAMGroupName">
    <constant>developers</constant>
  </setHeader>
  <to uri="aws2-iam:users?operation=addUserToGroup"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newUser
      steps:
        - setHeader:
            name: CamelAwsIAMUsername
            expression:
              simple:
                expression: "${header.name}"
        - to:
            uri: aws2-iam:users
            parameters:
              operation: createUser
        - log:
            message: "Created ${header.CamelAwsIAMUserArn}"
        - setHeader:
            name: CamelAwsIAMGroupName
            expression:
              constant:
                expression: developers
        - to:
            uri: aws2-iam:users
            parameters:
              operation: addUserToGroup
```

The word `users` after the colon is only a label. The group must exist.

And this one creates a policy from a JSON file, and gives it to a role:

**Java**

```java
from("file:policies?includeExt=json")
    .convertBodyTo(String.class)
    .setHeader("CamelAwsIAMPolicyName", simple("${file:onlyname.noext}"))
    .setHeader("CamelAwsIAMPolicyDocument", simple("${body}"))
    .to("aws2-iam:policies?operation=createPolicy")
    .setHeader("CamelAwsIAMRoleName", constant("orders-app"))
    .to("aws2-iam:policies?operation=attachRolePolicy");
```

**XML**

```xml
<route>
  <from uri="file:policies?includeExt=json"/>
  <convertBodyTo type="String"/>
  <setHeader name="CamelAwsIAMPolicyName">
    <simple>${file:onlyname.noext}</simple>
  </setHeader>
  <setHeader name="CamelAwsIAMPolicyDocument">
    <simple>${body}</simple>
  </setHeader>
  <to uri="aws2-iam:policies?operation=createPolicy"/>
  <setHeader name="CamelAwsIAMRoleName">
    <constant>orders-app</constant>
  </setHeader>
  <to uri="aws2-iam:policies?operation=attachRolePolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:policies
      parameters:
        includeExt: json
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelAwsIAMPolicyName
            expression:
              simple:
                expression: "${file:onlyname.noext}"
        - setHeader:
            name: CamelAwsIAMPolicyDocument
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: aws2-iam:policies
            parameters:
              operation: createPolicy
        - setHeader:
            name: CamelAwsIAMRoleName
            expression:
              constant:
                expression: orders-app
        - to:
            uri: aws2-iam:policies
            parameters:
              operation: attachRolePolicy
```

After `createPolicy`, the header `CamelAwsIAMPolicyArn` has the ARN of the policy, and `attachRolePolicy` reads it from there.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-iam.use-default-credentials-provider = true
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

IAM is the same in all regions, so you do not set one. Only for AWS in China and for AWS GovCloud, set `region`.

Your user or role needs the right of each operation that you use, such as `iam:CreateUser`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsIAMOperation`. The names of all headers start with `CamelAwsIAM`, which is left out here. The answer of AWS is the new body, as an object of the AWS library.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| **Users** |
| `createUser` | Creates a user. Sets `UserArn` and `UserId` | `Username` |
| `getUser`, `deleteUser` | Shows or deletes a user | `Username` |
| `listUsers` | Lists the users | `MaxItems`, `Marker` |
| **Access keys** |
| `createAccessKey` | Creates a key. **The body has the secret**, and AWS shows it only once | `Username` |
| `updateAccessKey` | Turns a key on or off, with `Active` or `Inactive` | `AccessKeyID`, `AccessKeyStatus`, `Username` |
| `deleteAccessKey` | Deletes a key | `AccessKeyID`, `Username` |
| `listAccessKeys` | Lists the keys, without the secrets | `Username`, `MaxItems`, `Marker` |
| **Groups** |
| `createGroup` | Creates a group. Sets `GroupArn` and `GroupId` | `GroupName`, `GroupPath` |
| `deleteGroup` | Deletes a group | `GroupName` |
| `listGroups` | Lists the groups | `MaxItems`, `Marker` |
| `addUserToGroup`, `removeUserFromGroup` | Changes the users of a group | `GroupName`, `Username` |
| **Roles** |
| `createRole` | Creates a role. Sets `RoleArn` and `RoleId` | `RoleName`, `AssumeRolePolicyDocument`, `RolePath`, `RoleDescription` |
| `getRole`, `deleteRole` | Shows or deletes a role | `RoleName` |
| `listRoles` | Lists the roles | `MaxItems`, `Marker` |
| **Policies** |
| `createPolicy` | Creates a policy. Sets `PolicyArn` and `PolicyId` | `PolicyName`, `PolicyDocument`, `PolicyPath`, `PolicyDescription` |
| `getPolicy`, `deletePolicy` | Shows or deletes a policy | `PolicyArn` |
| `listPolicies` | Lists the policies, also the ones of AWS | `MaxItems`, `Marker` |
| **Give a policy to somebody, or take it away** |
| `attachUserPolicy`, `detachUserPolicy` | For a user | `Username`, `PolicyArn` |
| `attachGroupPolicy`, `detachGroupPolicy` | For a group | `GroupName`, `PolicyArn` |
| `attachRolePolicy`, `detachRolePolicy` | For a role | `RoleName`, `PolicyArn` |
| **Instance profiles** |
| `createInstanceProfile` | Creates an instance profile, which gives a role to an EC2 machine. Sets `InstanceProfileArn` and `InstanceProfileId` | `InstanceProfileName`, `InstanceProfilePath` |
| `getInstanceProfile`, `deleteInstanceProfile` | Shows or deletes an instance profile | `InstanceProfileName` |
| `listInstanceProfiles` | Lists the instance profiles | `MaxItems`, `Marker` |
| `addRoleToInstanceProfile`, `removeRoleFromInstanceProfile` | Changes the role of an instance profile | `InstanceProfileName`, `RoleName` |

A list comes in pages. When the header `CamelAwsIAMIsTruncated` is `true`, copy the header `CamelAwsIAMNextMarker` to `CamelAwsIAMMarker`, and call it again.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:newUserWithTag")
    .setBody(constant(CreateUserRequest.builder().userName("anna")
        .tags(Tag.builder().key("team").value("shop").build()).build()))
    .to("aws2-iam:users?operation=createUser&pojoRequest=true");
```

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws iam --background
```

Tell Camel to use it:

```properties
camel.component.aws2-iam.access-key = accesskey
camel.component.aws2-iam.secret-key = secretkey
camel.component.aws2-iam.override-endpoint = true
camel.component.aws2-iam.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Identity and Access Management (IAM) endpoint is configured using URI syntax:

```
aws2-iam:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to IAM. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsIAMOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateUserRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the IAM client, as a region ID such as aws-global, which is the value of Region.AWS\_GLOBAL.id(). IAM is a global service: the default aws-global is for the standard AWS partition, and aws-cn-global and aws-us-gov-global are for the China and AWS GovCloud (US) partitions.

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
| **iamClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.iam.IamClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | IamClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of IAM uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of IAM trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-iam.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | IAM2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsIAMOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateUserRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and an empty body or a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of the IAM client, as a region ID such as aws-global, which is the value of Region.AWS\_GLOBAL.id(). IAM is a global service: the default aws-global is for the standard AWS partition, and aws-cn-global and aws-us-gov-global are for the China and AWS GovCloud (US) partitions.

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
| **iamClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.iam.IamClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used to build a client. The Camel endpoint does not close a client that is set or autowired. |  | IamClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of IAM connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of IAM uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of IAM trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Identity and Access Management (IAM) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsIAMOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listAccessKeys
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   listUsers
    
-   createAccessKey
    
-   deleteAccessKey
    
-   updateAccessKey
    
-   createGroup
    
-   deleteGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   listRoles
    
-   createPolicy
    
-   deletePolicy
    
-   getPolicy
    
-   listPolicies
    
-   attachUserPolicy
    
-   detachUserPolicy
    
-   attachGroupPolicy
    
-   detachGroupPolicy
    
-   attachRolePolicy
    
-   detachRolePolicy
    
-   createInstanceProfile
    
-   deleteInstanceProfile
    
-   getInstanceProfile
    
-   listInstanceProfiles
    
-   addRoleToInstanceProfile
    
-   removeRoleFromInstanceProfile
    





 |  | IAM2Operations |
| **CamelAwsIAMUsername** (producer) Constant: [`USERNAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USERNAME) | The name of the IAM user. createUser, deleteUser, getUser, addUserToGroup, removeUserFromGroup, attachUserPolicy and detachUserPolicy require it. listAccessKeys, createAccessKey, deleteAccessKey and updateAccessKey use it to select the user of the access key; when not set, IAM takes the user of the access key that signs the request. |  | String |
| **CamelAwsIAMAccessKeyID** (producer) Constant: [`ACCESS_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ACCESS_KEY_ID) | The ID of the access key that deleteAccessKey deletes or updateAccessKey updates. Both operations require it. |  | String |
| **CamelAwsIAMAccessKeyStatus** (producer) Constant: [`ACCESS_KEY_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ACCESS_KEY_STATUS) | The status that updateAccessKey sets on the access key: Active or Inactive, in any case. updateAccessKey requires it, and another value fails the exchange. |  | String |
| **CamelAwsIAMGroupName** (producer) Constant: [`GROUP_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_NAME) | The name of the IAM group. createGroup, deleteGroup, addUserToGroup, removeUserFromGroup, attachGroupPolicy and detachGroupPolicy require it. |  | String |
| **CamelAwsIAMGroupPath** (producer) Constant: [`GROUP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_PATH) | The path of the group that createGroup creates, such as /division\_abc/. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMMarker** (producer) Constant: [`MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#MARKER) | The marker of the CamelAwsIAMNextMarker header of the previous response, to get the next page of results of a list operation: listAccessKeys, listUsers, listGroups, listRoles, listPolicies or listInstanceProfiles. |  | String |
| **CamelAwsIAMMaxItems** (producer) Constant: [`MAX_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#MAX_ITEMS) | The maximum number of items in one page of results of a list operation: listAccessKeys, listUsers, listGroups, listRoles, listPolicies or listInstanceProfiles. IAM accepts 1 to 1000, and returns at most 100 items when not set. |  | Integer |
| **CamelAwsIAMIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#IS_TRUNCATED) | Whether a list operation has more results than it returned. When true, the CamelAwsIAMNextMarker header gives the marker of the next page. |  | Boolean |
| **CamelAwsIAMNextMarker** (producer) Constant: [`NEXT_MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#NEXT_MARKER) | The marker that a list operation sets when it has more results. Send it in the CamelAwsIAMMarker header to get the next page. |  | String |
| **CamelAwsIAMUserArn** (producer) Constant: [`USER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USER_ARN) | The ARN of the user that createUser created or getUser returned. |  | String |
| **CamelAwsIAMUserId** (producer) Constant: [`USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#USER_ID) | The unique ID that IAM gave to the user that createUser created or getUser returned. |  | String |
| **CamelAwsIAMGroupArn** (producer) Constant: [`GROUP_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_ARN) | The ARN of the group that createGroup created. |  | String |
| **CamelAwsIAMGroupId** (producer) Constant: [`GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#GROUP_ID) | The unique ID that IAM gave to the group that createGroup created. |  | String |
| **CamelAwsIAMRoleName** (producer) Constant: [`ROLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_NAME) | The name of the IAM role. createRole, deleteRole, getRole, attachRolePolicy, detachRolePolicy, addRoleToInstanceProfile and removeRoleFromInstanceProfile require it. |  | String |
| **CamelAwsIAMRolePath** (producer) Constant: [`ROLE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_PATH) | The path of the role that createRole creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMAssumeRolePolicyDocument** (producer) Constant: [`ASSUME_ROLE_POLICY_DOCUMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ASSUME_ROLE_POLICY_DOCUMENT) | The trust policy of the role that createRole creates, as a JSON policy document that says which principals can assume the role. createRole requires it. |  | String |
| **CamelAwsIAMRoleArn** (producer) Constant: [`ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_ARN) | The ARN of the role that createRole created or getRole returned. |  | String |
| **CamelAwsIAMRoleId** (producer) Constant: [`ROLE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_ID) | The unique ID that IAM gave to the role that createRole created or getRole returned. |  | String |
| **CamelAwsIAMRoleDescription** (producer) Constant: [`ROLE_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#ROLE_DESCRIPTION) | The description of the role that createRole creates. |  | String |
| **CamelAwsIAMPolicyName** (producer) Constant: [`POLICY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_NAME) | The name of the managed policy that createPolicy creates. createPolicy requires it. |  | String |
| **CamelAwsIAMPolicyPath** (producer) Constant: [`POLICY_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_PATH) | The path of the managed policy that createPolicy creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMPolicyDocument** (producer) Constant: [`POLICY_DOCUMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_DOCUMENT) | The JSON policy document of the managed policy that createPolicy creates, with the permissions of the policy. createPolicy requires it. |  | String |
| **CamelAwsIAMPolicyArn** (producer) Constant: [`POLICY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_ARN) | The ARN of the managed policy. deletePolicy, getPolicy and the operations that attach a policy to or detach it from a user, group or role require it. createPolicy and getPolicy set it to the ARN of the created or returned policy. |  | String |
| **CamelAwsIAMPolicyId** (producer) Constant: [`POLICY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_ID) | The unique ID that IAM gave to the managed policy that createPolicy created or getPolicy returned. |  | String |
| **CamelAwsIAMPolicyDescription** (producer) Constant: [`POLICY_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#POLICY_DESCRIPTION) | The description of the managed policy that createPolicy creates. |  | String |
| **CamelAwsIAMInstanceProfileName** (producer) Constant: [`INSTANCE_PROFILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_NAME) | The name of the instance profile. createInstanceProfile, deleteInstanceProfile, getInstanceProfile, addRoleToInstanceProfile and removeRoleFromInstanceProfile require it. |  | String |
| **CamelAwsIAMInstanceProfilePath** (producer) Constant: [`INSTANCE_PROFILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_PATH) | The path of the instance profile that createInstanceProfile creates. When not set, IAM uses the path /. |  | String |
| **CamelAwsIAMInstanceProfileArn** (producer) Constant: [`INSTANCE_PROFILE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_ARN) | The ARN of the instance profile that createInstanceProfile created or getInstanceProfile returned. |  | String |
| **CamelAwsIAMInstanceProfileId** (producer) Constant: [`INSTANCE_PROFILE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-iam/latest/org/apache/camel/component/aws2/iam/IAM2Constants.html#INSTANCE_PROFILE_ID) | The unique ID that IAM gave to the instance profile that createInstanceProfile created or getInstanceProfile returned. |  | String |

## Message Body

The message body at each side of the AWS Identity and Access Management (IAM) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the names, the ARNs and the policy documents come from headers, such as CamelAwsIAMUsername. With pojoRequest=true the request of the AWS SDK for the operation, such as a CreateUserRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the CreateUserResponse of createUser; the create and get operations put the ARN and the id in headers too. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).