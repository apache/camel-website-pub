# AWS Elastic Compute Cloud (EC2)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start, stop and look at virtual machines in Amazon EC2. AWS calls them instances.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-ec2.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-ec2.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws ec2` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-ec2</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-ec2-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-ec2</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-ec2` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Example

This route stops two test machines each evening from Monday to Friday, to save money:

**Java**

```java
from("quartz:evening?cron=0+0+19+?+*+MON-FRI")
    .setHeader("CamelAwsEC2InstancesIds",
        constant("i-0a1b2c3d4e5f60001,i-0a1b2c3d4e5f60002"))
    .to("aws2-ec2:test?operation=stopInstances")
    .log("${body.stoppingInstances.size} machines stop now");
```

**XML**

```xml
<route>
  <from uri="quartz:evening?cron=0+0+19+?+*+MON-FRI"/>
  <setHeader name="CamelAwsEC2InstancesIds">
    <constant>i-0a1b2c3d4e5f60001,i-0a1b2c3d4e5f60002</constant>
  </setHeader>
  <to uri="aws2-ec2:test?operation=stopInstances"/>
  <log message="${body.stoppingInstances.size} machines stop now"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:evening
      parameters:
        cron: "0 0 19 ? * MON-FRI"
      steps:
        - setHeader:
            name: CamelAwsEC2InstancesIds
            expression:
              constant:
                expression: i-0a1b2c3d4e5f60001,i-0a1b2c3d4e5f60002
        - to:
            uri: aws2-ec2:test
            parameters:
              operation: stopInstances
        - log:
            message: "${body.stoppingInstances.size} machines stop now"
```

The header can be a text with commas, or a list. The word `test` after the colon is only a label. The time comes from [Quartz](quartz-component.md).

## Look at Your Machines

`describeInstances` gives all machines of the region. AWS puts them in groups, which it calls reservations:

**Java**

```java
from("direct:machines")
    .to("aws2-ec2:test?operation=describeInstances")
    .transformDataType("aws2-ec2:application-json")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:machines"/>
  <to uri="aws2-ec2:test?operation=describeInstances"/>
  <transformDataType toType="aws2-ec2:application-json"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:machines
      steps:
        - to:
            uri: aws2-ec2:test
            parameters:
              operation: describeInstances
        - transformDataType:
            toType: aws2-ec2:application-json
        - log:
            message: "${body}"
```

The answer is an object of the AWS library. The step [Transform Data Type](eips/transformDataType-eip.md) turns it into JSON, with the same names as the AWS command line has, such as `Reservations` and `InstanceId`. A time is written in milliseconds since 1970. Camel then also sets the header `Content-Type` to `application/json`.

To ask only for some machines, set the header `CamelAwsEC2InstancesIds`. To filter in another way, such as by tag, make [your own request](#_using_a_pojo_as_body).

A list comes in pages. When the header `CamelAwsEC2IsTruncated` is `true`, there is a next page, and `CamelAwsEC2NextToken` has its token. Call the same operation again to get it. Set the size of a page with `CamelAwsEC2MaxResults`.

## Create Machines

You must set the image, the type, and how many you want, at least and at most:

**Java**

```java
from("direct:newMachine")
    .setHeader("CamelAwsEC2ImageId", constant("ami-0123456789abcdef0"))
    .setHeader("CamelAwsEC2InstanceType", constant("t3.micro"))
    .setHeader("CamelAwsEC2InstanceMinCount", constant("1"))
    .setHeader("CamelAwsEC2InstanceMaxCount", constant("1"))
    .to("aws2-ec2:test?operation=createAndRunInstances")
    .log("New machine ${body.instances[0].instanceId}");
```

**XML**

```xml
<route>
  <from uri="direct:newMachine"/>
  <setHeader name="CamelAwsEC2ImageId">
    <constant>ami-0123456789abcdef0</constant>
  </setHeader>
  <setHeader name="CamelAwsEC2InstanceType">
    <constant>t3.micro</constant>
  </setHeader>
  <setHeader name="CamelAwsEC2InstanceMinCount">
    <constant>1</constant>
  </setHeader>
  <setHeader name="CamelAwsEC2InstanceMaxCount">
    <constant>1</constant>
  </setHeader>
  <to uri="aws2-ec2:test?operation=createAndRunInstances"/>
  <log message="New machine ${body.instances[0].instanceId}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newMachine
      steps:
        - setHeader:
            name: CamelAwsEC2ImageId
            expression:
              constant:
                expression: ami-0123456789abcdef0
        - setHeader:
            name: CamelAwsEC2InstanceType
            expression:
              constant:
                expression: t3.micro
        - setHeader:
            name: CamelAwsEC2InstanceMinCount
            expression:
              constant:
                expression: "1"
        - setHeader:
            name: CamelAwsEC2InstanceMaxCount
            expression:
              constant:
                expression: "1"
        - to:
            uri: aws2-ec2:test
            parameters:
              operation: createAndRunInstances
        - log:
            message: "New machine ${body.instances[0].instanceId}"
```

> **Warning**
> A machine costs money until you end it with `terminateInstances`. This deletes the machine for good. `stopInstances` only turns it off, and its disk still costs money.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-ec2.use-default-credentials-provider = true
camel.component.aws2-ec2.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `ec2:StopInstances`.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws ec2 --background
```

Tell Camel to use it:

```properties
camel.component.aws2-ec2.access-key = accesskey
camel.component.aws2-ec2.secret-key = secretkey
camel.component.aws2-ec2.region = us-east-1
camel.component.aws2-ec2.override-endpoint = true
camel.component.aws2-ec2.uri-endpoint-override = http://localhost:4566
```

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsEC2Operation`. The names of all headers start with `CamelAwsEC2`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `describeInstances` | Shows the machines | `InstancesIds`, `MaxResults`, `NextToken` |
| `describeInstancesStatus` | Shows if they run and are healthy | `InstancesIds`, `MaxResults`, `NextToken` |
| `startInstances`, `stopInstances`, `rebootInstances` | Turns machines on or off, or starts them again | `InstancesIds` |
| `createAndRunInstances` | Creates machines | `ImageId`, `InstanceType`, `InstanceMinCount`, `InstanceMaxCount`, `InstancesKeyPair`, `InstanceSecurityGroups`, `SubnetId`, `InstanceMonitoring`, `InstanceEbsOptimized`, `InstanceKernelId`, `InstancesPlacement`, `InstancesClientToken` |
| `terminateInstances` | Deletes machines | `InstancesIds` |
| `monitorInstances`, `unmonitorInstances` | Turns the detailed monitoring on or off | `InstancesIds` |
| `createTags`, `deleteTags` | Adds or removes tags | `InstancesIds`, `InstancesTags` |

`CamelAwsEC2InstanceSecurityGroups` is a list of names, and `CamelAwsEC2InstancesTags` is a list of `Tag` objects of the AWS library. After `rebootInstances`, the body is still your message, as AWS has no answer.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:testMachines")
    .setBody(constant(DescribeInstancesRequest.builder()
        .filters(
            Filter.builder().name("tag:stage").values("test").build(),
            Filter.builder().name("instance-state-name")
                .values("running").build())
        .build()))
    .to("aws2-ec2:test?operation=describeInstances&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Elastic Compute Cloud (EC2) endpoint is configured using URI syntax:

```
aws2-ec2:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name for the endpoint, of your choice. The component does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsEC2Operation header replaces this option.

Enum values:

-   createAndRunInstances
    
-   startInstances
    
-   stopInstances
    
-   terminateInstances
    
-   describeInstances
    
-   describeInstancesStatus
    
-   rebootInstances
    
-   monitorInstances
    
-   unmonitorInstances
    
-   createTags
    
-   deleteTags
    





 |  | AWS2EC2Operations |
| **overrideEndpoint** (producer) | Whether the EC2 client sends the requests to the URI of the uriEndpointOverride option instead of the EC2 endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DescribeInstancesRequest for describeInstances. If true, the producer sends that request as it is, and a body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of the EC2 service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI that the EC2 client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **amazonEc2Client** (producer (advanced)) | **Autowired** To use a custom software.amazon.awssdk.services.ec2.Ec2Client. When this option is set or autowired, the region, credentials, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | Ec2Client |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the EC2 client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the EC2 client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the EC2 client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile to load when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can set. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the EC2 client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the EC2 client loads the credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, web identity token, the shared credentials and config files, and container or instance profile credentials. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the EC2 client loads the credentials of a profile of the shared AWS credentials and config files. The profileCredentialsName option names the profile. It takes precedence over useSessionCredentials and the accessKey and secretKey options. | false | boolean |
| **useSessionCredentials** (security) | Whether the EC2 client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example to assume an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-ec2.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint uses a copy of it. |  | AWS2EC2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsEC2Operation header replaces this option.

Enum values:

-   createAndRunInstances
    
-   startInstances
    
-   stopInstances
    
-   terminateInstances
    
-   describeInstances
    
-   describeInstancesStatus
    
-   rebootInstances
    
-   monitorInstances
    
-   unmonitorInstances
    
-   createTags
    
-   deleteTags
    





 |  | AWS2EC2Operations |
| **overrideEndpoint** (producer) | Whether the EC2 client sends the requests to the URI of the uriEndpointOverride option instead of the EC2 endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DescribeInstancesRequest for describeInstances. If true, the producer sends that request as it is, and a body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of the EC2 service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI that the EC2 client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **amazonEc2Client** (producer (advanced)) | **Autowired** To use a custom software.amazon.awssdk.services.ec2.Ec2Client. When this option is set or autowired, the region, credentials, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | Ec2Client |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the EC2 client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the EC2 client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the EC2 client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile to load when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can set. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the EC2 client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the EC2 client loads the credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, web identity token, the shared credentials and config files, and container or instance profile credentials. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the EC2 client loads the credentials of a profile of the shared AWS credentials and config files. The profileCredentialsName option names the profile. It takes precedence over useSessionCredentials and the accessKey and secretKey options. | false | boolean |
| **useSessionCredentials** (security) | Whether the EC2 client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example to assume an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Elastic Compute Cloud (EC2) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsEC2ImageId** (producer) Constant: [`IMAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#IMAGE_ID) | The ID of the Amazon Machine Image (AMI) to launch, for createAndRunInstances, which requires it. |  | String |
| **CamelAwsEC2InstanceType** (producer) Constant: [`INSTANCE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_TYPE) | 
The instance type of the instances to launch, for createAndRunInstances, which requires it. It is an InstanceType, its AWS value (such as t2.micro), or the name of the constant (such as T2\_MICRO).

Enum values:

-   a1.medium
    
-   a1.large
    
-   a1.xlarge
    
-   a1.2xlarge
    
-   a1.4xlarge
    
-   a1.metal
    
-   c1.medium
    
-   c1.xlarge
    
-   c3.large
    
-   c3.xlarge
    
-   c3.2xlarge
    
-   c3.4xlarge
    
-   c3.8xlarge
    
-   c4.large
    
-   c4.xlarge
    
-   c4.2xlarge
    
-   c4.4xlarge
    
-   c4.8xlarge
    
-   c5.large
    
-   c5.xlarge
    
-   c5.2xlarge
    
-   c5.4xlarge
    
-   c5.9xlarge
    
-   c5.12xlarge
    
-   c5.18xlarge
    
-   c5.24xlarge
    
-   c5.metal
    
-   c5a.large
    
-   c5a.xlarge
    
-   c5a.2xlarge
    
-   c5a.4xlarge
    
-   c5a.8xlarge
    
-   c5a.12xlarge
    
-   c5a.16xlarge
    
-   c5a.24xlarge
    
-   c5ad.large
    
-   c5ad.xlarge
    
-   c5ad.2xlarge
    
-   c5ad.4xlarge
    
-   c5ad.8xlarge
    
-   c5ad.12xlarge
    
-   c5ad.16xlarge
    
-   c5ad.24xlarge
    
-   c5d.large
    
-   c5d.xlarge
    
-   c5d.2xlarge
    
-   c5d.4xlarge
    
-   c5d.9xlarge
    
-   c5d.12xlarge
    
-   c5d.18xlarge
    
-   c5d.24xlarge
    
-   c5d.metal
    
-   c5n.large
    
-   c5n.xlarge
    
-   c5n.2xlarge
    
-   c5n.4xlarge
    
-   c5n.9xlarge
    
-   c5n.18xlarge
    
-   c5n.metal
    
-   c6g.medium
    
-   c6g.large
    
-   c6g.xlarge
    
-   c6g.2xlarge
    
-   c6g.4xlarge
    
-   c6g.8xlarge
    
-   c6g.12xlarge
    
-   c6g.16xlarge
    
-   c6g.metal
    
-   c6gd.medium
    
-   c6gd.large
    
-   c6gd.xlarge
    
-   c6gd.2xlarge
    
-   c6gd.4xlarge
    
-   c6gd.8xlarge
    
-   c6gd.12xlarge
    
-   c6gd.16xlarge
    
-   c6gd.metal
    
-   c6gn.medium
    
-   c6gn.large
    
-   c6gn.xlarge
    
-   c6gn.2xlarge
    
-   c6gn.4xlarge
    
-   c6gn.8xlarge
    
-   c6gn.12xlarge
    
-   c6gn.16xlarge
    
-   c6i.large
    
-   c6i.xlarge
    
-   c6i.2xlarge
    
-   c6i.4xlarge
    
-   c6i.8xlarge
    
-   c6i.12xlarge
    
-   c6i.16xlarge
    
-   c6i.24xlarge
    
-   c6i.32xlarge
    
-   c6i.metal
    
-   cc1.4xlarge
    
-   cc2.8xlarge
    
-   cg1.4xlarge
    
-   cr1.8xlarge
    
-   d2.xlarge
    
-   d2.2xlarge
    
-   d2.4xlarge
    
-   d2.8xlarge
    
-   d3.xlarge
    
-   d3.2xlarge
    
-   d3.4xlarge
    
-   d3.8xlarge
    
-   d3en.xlarge
    
-   d3en.2xlarge
    
-   d3en.4xlarge
    
-   d3en.6xlarge
    
-   d3en.8xlarge
    
-   d3en.12xlarge
    
-   dl1.24xlarge
    
-   f1.2xlarge
    
-   f1.4xlarge
    
-   f1.16xlarge
    
-   g2.2xlarge
    
-   g2.8xlarge
    
-   g3.4xlarge
    
-   g3.8xlarge
    
-   g3.16xlarge
    
-   g3s.xlarge
    
-   g4ad.xlarge
    
-   g4ad.2xlarge
    
-   g4ad.4xlarge
    
-   g4ad.8xlarge
    
-   g4ad.16xlarge
    
-   g4dn.xlarge
    
-   g4dn.2xlarge
    
-   g4dn.4xlarge
    
-   g4dn.8xlarge
    
-   g4dn.12xlarge
    
-   g4dn.16xlarge
    
-   g4dn.metal
    
-   g5.xlarge
    
-   g5.2xlarge
    
-   g5.4xlarge
    
-   g5.8xlarge
    
-   g5.12xlarge
    
-   g5.16xlarge
    
-   g5.24xlarge
    
-   g5.48xlarge
    
-   g5g.xlarge
    
-   g5g.2xlarge
    
-   g5g.4xlarge
    
-   g5g.8xlarge
    
-   g5g.16xlarge
    
-   g5g.metal
    
-   hi1.4xlarge
    
-   hpc6a.48xlarge
    
-   hs1.8xlarge
    
-   h1.2xlarge
    
-   h1.4xlarge
    
-   h1.8xlarge
    
-   h1.16xlarge
    
-   i2.xlarge
    
-   i2.2xlarge
    
-   i2.4xlarge
    
-   i2.8xlarge
    
-   i3.large
    
-   i3.xlarge
    
-   i3.2xlarge
    
-   i3.4xlarge
    
-   i3.8xlarge
    
-   i3.16xlarge
    
-   i3.metal
    
-   i3en.large
    
-   i3en.xlarge
    
-   i3en.2xlarge
    
-   i3en.3xlarge
    
-   i3en.6xlarge
    
-   i3en.12xlarge
    
-   i3en.24xlarge
    
-   i3en.metal
    
-   im4gn.large
    
-   im4gn.xlarge
    
-   im4gn.2xlarge
    
-   im4gn.4xlarge
    
-   im4gn.8xlarge
    
-   im4gn.16xlarge
    
-   inf1.xlarge
    
-   inf1.2xlarge
    
-   inf1.6xlarge
    
-   inf1.24xlarge
    
-   is4gen.medium
    
-   is4gen.large
    
-   is4gen.xlarge
    
-   is4gen.2xlarge
    
-   is4gen.4xlarge
    
-   is4gen.8xlarge
    
-   m1.small
    
-   m1.medium
    
-   m1.large
    
-   m1.xlarge
    
-   m2.xlarge
    
-   m2.2xlarge
    
-   m2.4xlarge
    
-   m3.medium
    
-   m3.large
    
-   m3.xlarge
    
-   m3.2xlarge
    
-   m4.large
    
-   m4.xlarge
    
-   m4.2xlarge
    
-   m4.4xlarge
    
-   m4.10xlarge
    
-   m4.16xlarge
    
-   m5.large
    
-   m5.xlarge
    
-   m5.2xlarge
    
-   m5.4xlarge
    
-   m5.8xlarge
    
-   m5.12xlarge
    
-   m5.16xlarge
    
-   m5.24xlarge
    
-   m5.metal
    
-   m5a.large
    
-   m5a.xlarge
    
-   m5a.2xlarge
    
-   m5a.4xlarge
    
-   m5a.8xlarge
    
-   m5a.12xlarge
    
-   m5a.16xlarge
    
-   m5a.24xlarge
    
-   m5ad.large
    
-   m5ad.xlarge
    
-   m5ad.2xlarge
    
-   m5ad.4xlarge
    
-   m5ad.8xlarge
    
-   m5ad.12xlarge
    
-   m5ad.16xlarge
    
-   m5ad.24xlarge
    
-   m5d.large
    
-   m5d.xlarge
    
-   m5d.2xlarge
    
-   m5d.4xlarge
    
-   m5d.8xlarge
    
-   m5d.12xlarge
    
-   m5d.16xlarge
    
-   m5d.24xlarge
    
-   m5d.metal
    
-   m5dn.large
    
-   m5dn.xlarge
    
-   m5dn.2xlarge
    
-   m5dn.4xlarge
    
-   m5dn.8xlarge
    
-   m5dn.12xlarge
    
-   m5dn.16xlarge
    
-   m5dn.24xlarge
    
-   m5dn.metal
    
-   m5n.large
    
-   m5n.xlarge
    
-   m5n.2xlarge
    
-   m5n.4xlarge
    
-   m5n.8xlarge
    
-   m5n.12xlarge
    
-   m5n.16xlarge
    
-   m5n.24xlarge
    
-   m5n.metal
    
-   m5zn.large
    
-   m5zn.xlarge
    
-   m5zn.2xlarge
    
-   m5zn.3xlarge
    
-   m5zn.6xlarge
    
-   m5zn.12xlarge
    
-   m5zn.metal
    
-   m6a.large
    
-   m6a.xlarge
    
-   m6a.2xlarge
    
-   m6a.4xlarge
    
-   m6a.8xlarge
    
-   m6a.12xlarge
    
-   m6a.16xlarge
    
-   m6a.24xlarge
    
-   m6a.32xlarge
    
-   m6a.48xlarge
    
-   m6g.metal
    
-   m6g.medium
    
-   m6g.large
    
-   m6g.xlarge
    
-   m6g.2xlarge
    
-   m6g.4xlarge
    
-   m6g.8xlarge
    
-   m6g.12xlarge
    
-   m6g.16xlarge
    
-   m6gd.metal
    
-   m6gd.medium
    
-   m6gd.large
    
-   m6gd.xlarge
    
-   m6gd.2xlarge
    
-   m6gd.4xlarge
    
-   m6gd.8xlarge
    
-   m6gd.12xlarge
    
-   m6gd.16xlarge
    
-   m6i.large
    
-   m6i.xlarge
    
-   m6i.2xlarge
    
-   m6i.4xlarge
    
-   m6i.8xlarge
    
-   m6i.12xlarge
    
-   m6i.16xlarge
    
-   m6i.24xlarge
    
-   m6i.32xlarge
    
-   m6i.metal
    
-   mac1.metal
    
-   p2.xlarge
    
-   p2.8xlarge
    
-   p2.16xlarge
    
-   p3.2xlarge
    
-   p3.8xlarge
    
-   p3.16xlarge
    
-   p3dn.24xlarge
    
-   p4d.24xlarge
    
-   r3.large
    
-   r3.xlarge
    
-   r3.2xlarge
    
-   r3.4xlarge
    
-   r3.8xlarge
    
-   r4.large
    
-   r4.xlarge
    
-   r4.2xlarge
    
-   r4.4xlarge
    
-   r4.8xlarge
    
-   r4.16xlarge
    
-   r5.large
    
-   r5.xlarge
    
-   r5.2xlarge
    
-   r5.4xlarge
    
-   r5.8xlarge
    
-   r5.12xlarge
    
-   r5.16xlarge
    
-   r5.24xlarge
    
-   r5.metal
    
-   r5a.large
    
-   r5a.xlarge
    
-   r5a.2xlarge
    
-   r5a.4xlarge
    
-   r5a.8xlarge
    
-   r5a.12xlarge
    
-   r5a.16xlarge
    
-   r5a.24xlarge
    
-   r5ad.large
    
-   r5ad.xlarge
    
-   r5ad.2xlarge
    
-   r5ad.4xlarge
    
-   r5ad.8xlarge
    
-   r5ad.12xlarge
    
-   r5ad.16xlarge
    
-   r5ad.24xlarge
    
-   r5b.large
    
-   r5b.xlarge
    
-   r5b.2xlarge
    
-   r5b.4xlarge
    
-   r5b.8xlarge
    
-   r5b.12xlarge
    
-   r5b.16xlarge
    
-   r5b.24xlarge
    
-   r5b.metal
    
-   r5d.large
    
-   r5d.xlarge
    
-   r5d.2xlarge
    
-   r5d.4xlarge
    
-   r5d.8xlarge
    
-   r5d.12xlarge
    
-   r5d.16xlarge
    
-   r5d.24xlarge
    
-   r5d.metal
    
-   r5dn.large
    
-   r5dn.xlarge
    
-   r5dn.2xlarge
    
-   r5dn.4xlarge
    
-   r5dn.8xlarge
    
-   r5dn.12xlarge
    
-   r5dn.16xlarge
    
-   r5dn.24xlarge
    
-   r5dn.metal
    
-   r5n.large
    
-   r5n.xlarge
    
-   r5n.2xlarge
    
-   r5n.4xlarge
    
-   r5n.8xlarge
    
-   r5n.12xlarge
    
-   r5n.16xlarge
    
-   r5n.24xlarge
    
-   r5n.metal
    
-   r6g.medium
    
-   r6g.large
    
-   r6g.xlarge
    
-   r6g.2xlarge
    
-   r6g.4xlarge
    
-   r6g.8xlarge
    
-   r6g.12xlarge
    
-   r6g.16xlarge
    
-   r6g.metal
    
-   r6gd.medium
    
-   r6gd.large
    
-   r6gd.xlarge
    
-   r6gd.2xlarge
    
-   r6gd.4xlarge
    
-   r6gd.8xlarge
    
-   r6gd.12xlarge
    
-   r6gd.16xlarge
    
-   r6gd.metal
    
-   r6i.large
    
-   r6i.xlarge
    
-   r6i.2xlarge
    
-   r6i.4xlarge
    
-   r6i.8xlarge
    
-   r6i.12xlarge
    
-   r6i.16xlarge
    
-   r6i.24xlarge
    
-   r6i.32xlarge
    
-   r6i.metal
    
-   t1.micro
    
-   t2.nano
    
-   t2.micro
    
-   t2.small
    
-   t2.medium
    
-   t2.large
    
-   t2.xlarge
    
-   t2.2xlarge
    
-   t3.nano
    
-   t3.micro
    
-   t3.small
    
-   t3.medium
    
-   t3.large
    
-   t3.xlarge
    
-   t3.2xlarge
    
-   t3a.nano
    
-   t3a.micro
    
-   t3a.small
    
-   t3a.medium
    
-   t3a.large
    
-   t3a.xlarge
    
-   t3a.2xlarge
    
-   t4g.nano
    
-   t4g.micro
    
-   t4g.small
    
-   t4g.medium
    
-   t4g.large
    
-   t4g.xlarge
    
-   t4g.2xlarge
    
-   u-6tb1.56xlarge
    
-   u-6tb1.112xlarge
    
-   u-9tb1.112xlarge
    
-   u-12tb1.112xlarge
    
-   u-6tb1.metal
    
-   u-9tb1.metal
    
-   u-12tb1.metal
    
-   u-18tb1.metal
    
-   u-24tb1.metal
    
-   vt1.3xlarge
    
-   vt1.6xlarge
    
-   vt1.24xlarge
    
-   x1.16xlarge
    
-   x1.32xlarge
    
-   x1e.xlarge
    
-   x1e.2xlarge
    
-   x1e.4xlarge
    
-   x1e.8xlarge
    
-   x1e.16xlarge
    
-   x1e.32xlarge
    
-   x2iezn.2xlarge
    
-   x2iezn.4xlarge
    
-   x2iezn.6xlarge
    
-   x2iezn.8xlarge
    
-   x2iezn.12xlarge
    
-   x2iezn.metal
    
-   x2gd.medium
    
-   x2gd.large
    
-   x2gd.xlarge
    
-   x2gd.2xlarge
    
-   x2gd.4xlarge
    
-   x2gd.8xlarge
    
-   x2gd.12xlarge
    
-   x2gd.16xlarge
    
-   x2gd.metal
    
-   z1d.large
    
-   z1d.xlarge
    
-   z1d.2xlarge
    
-   z1d.3xlarge
    
-   z1d.6xlarge
    
-   z1d.12xlarge
    
-   z1d.metal
    
-   x2idn.16xlarge
    
-   x2idn.24xlarge
    
-   x2idn.32xlarge
    
-   x2iedn.xlarge
    
-   x2iedn.2xlarge
    
-   x2iedn.4xlarge
    
-   x2iedn.8xlarge
    
-   x2iedn.16xlarge
    
-   x2iedn.24xlarge
    
-   x2iedn.32xlarge
    
-   c6a.large
    
-   c6a.xlarge
    
-   c6a.2xlarge
    
-   c6a.4xlarge
    
-   c6a.8xlarge
    
-   c6a.12xlarge
    
-   c6a.16xlarge
    
-   c6a.24xlarge
    
-   c6a.32xlarge
    
-   c6a.48xlarge
    
-   c6a.metal
    
-   m6a.metal
    
-   i4i.large
    
-   i4i.xlarge
    
-   i4i.2xlarge
    
-   i4i.4xlarge
    
-   i4i.8xlarge
    
-   i4i.16xlarge
    
-   i4i.32xlarge
    
-   i4i.metal
    
-   x2idn.metal
    
-   x2iedn.metal
    
-   c7g.medium
    
-   c7g.large
    
-   c7g.xlarge
    
-   c7g.2xlarge
    
-   c7g.4xlarge
    
-   c7g.8xlarge
    
-   c7g.12xlarge
    
-   c7g.16xlarge
    
-   mac2.metal
    
-   c6id.large
    
-   c6id.xlarge
    
-   c6id.2xlarge
    
-   c6id.4xlarge
    
-   c6id.8xlarge
    
-   c6id.12xlarge
    
-   c6id.16xlarge
    
-   c6id.24xlarge
    
-   c6id.32xlarge
    
-   c6id.metal
    
-   m6id.large
    
-   m6id.xlarge
    
-   m6id.2xlarge
    
-   m6id.4xlarge
    
-   m6id.8xlarge
    
-   m6id.12xlarge
    
-   m6id.16xlarge
    
-   m6id.24xlarge
    
-   m6id.32xlarge
    
-   m6id.metal
    
-   r6id.large
    
-   r6id.xlarge
    
-   r6id.2xlarge
    
-   r6id.4xlarge
    
-   r6id.8xlarge
    
-   r6id.12xlarge
    
-   r6id.16xlarge
    
-   r6id.24xlarge
    
-   r6id.32xlarge
    
-   r6id.metal
    
-   r6a.large
    
-   r6a.xlarge
    
-   r6a.2xlarge
    
-   r6a.4xlarge
    
-   r6a.8xlarge
    
-   r6a.12xlarge
    
-   r6a.16xlarge
    
-   r6a.24xlarge
    
-   r6a.32xlarge
    
-   r6a.48xlarge
    
-   r6a.metal
    
-   p4de.24xlarge
    
-   u-3tb1.56xlarge
    
-   u-18tb1.112xlarge
    
-   u-24tb1.112xlarge
    
-   trn1.2xlarge
    
-   trn1.32xlarge
    
-   hpc6id.32xlarge
    
-   c6in.large
    
-   c6in.xlarge
    
-   c6in.2xlarge
    
-   c6in.4xlarge
    
-   c6in.8xlarge
    
-   c6in.12xlarge
    
-   c6in.16xlarge
    
-   c6in.24xlarge
    
-   c6in.32xlarge
    
-   m6in.large
    
-   m6in.xlarge
    
-   m6in.2xlarge
    
-   m6in.4xlarge
    
-   m6in.8xlarge
    
-   m6in.12xlarge
    
-   m6in.16xlarge
    
-   m6in.24xlarge
    
-   m6in.32xlarge
    
-   m6idn.large
    
-   m6idn.xlarge
    
-   m6idn.2xlarge
    
-   m6idn.4xlarge
    
-   m6idn.8xlarge
    
-   m6idn.12xlarge
    
-   m6idn.16xlarge
    
-   m6idn.24xlarge
    
-   m6idn.32xlarge
    
-   r6in.large
    
-   r6in.xlarge
    
-   r6in.2xlarge
    
-   r6in.4xlarge
    
-   r6in.8xlarge
    
-   r6in.12xlarge
    
-   r6in.16xlarge
    
-   r6in.24xlarge
    
-   r6in.32xlarge
    
-   r6idn.large
    
-   r6idn.xlarge
    
-   r6idn.2xlarge
    
-   r6idn.4xlarge
    
-   r6idn.8xlarge
    
-   r6idn.12xlarge
    
-   r6idn.16xlarge
    
-   r6idn.24xlarge
    
-   r6idn.32xlarge
    
-   c7g.metal
    
-   m7g.medium
    
-   m7g.large
    
-   m7g.xlarge
    
-   m7g.2xlarge
    
-   m7g.4xlarge
    
-   m7g.8xlarge
    
-   m7g.12xlarge
    
-   m7g.16xlarge
    
-   m7g.metal
    
-   r7g.medium
    
-   r7g.large
    
-   r7g.xlarge
    
-   r7g.2xlarge
    
-   r7g.4xlarge
    
-   r7g.8xlarge
    
-   r7g.12xlarge
    
-   r7g.16xlarge
    
-   r7g.metal
    
-   c6in.metal
    
-   m6in.metal
    
-   m6idn.metal
    
-   r6in.metal
    
-   r6idn.metal
    
-   inf2.xlarge
    
-   inf2.8xlarge
    
-   inf2.24xlarge
    
-   inf2.48xlarge
    
-   trn1n.32xlarge
    
-   i4g.large
    
-   i4g.xlarge
    
-   i4g.2xlarge
    
-   i4g.4xlarge
    
-   i4g.8xlarge
    
-   i4g.16xlarge
    
-   hpc7g.4xlarge
    
-   hpc7g.8xlarge
    
-   hpc7g.16xlarge
    
-   c7gn.medium
    
-   c7gn.large
    
-   c7gn.xlarge
    
-   c7gn.2xlarge
    
-   c7gn.4xlarge
    
-   c7gn.8xlarge
    
-   c7gn.12xlarge
    
-   c7gn.16xlarge
    
-   p5.48xlarge
    
-   m7i.large
    
-   m7i.xlarge
    
-   m7i.2xlarge
    
-   m7i.4xlarge
    
-   m7i.8xlarge
    
-   m7i.12xlarge
    
-   m7i.16xlarge
    
-   m7i.24xlarge
    
-   m7i.48xlarge
    
-   m7i-flex.large
    
-   m7i-flex.xlarge
    
-   m7i-flex.2xlarge
    
-   m7i-flex.4xlarge
    
-   m7i-flex.8xlarge
    
-   m7a.medium
    
-   m7a.large
    
-   m7a.xlarge
    
-   m7a.2xlarge
    
-   m7a.4xlarge
    
-   m7a.8xlarge
    
-   m7a.12xlarge
    
-   m7a.16xlarge
    
-   m7a.24xlarge
    
-   m7a.32xlarge
    
-   m7a.48xlarge
    
-   m7a.metal-48xl
    
-   hpc7a.12xlarge
    
-   hpc7a.24xlarge
    
-   hpc7a.48xlarge
    
-   hpc7a.96xlarge
    
-   c7gd.medium
    
-   c7gd.large
    
-   c7gd.xlarge
    
-   c7gd.2xlarge
    
-   c7gd.4xlarge
    
-   c7gd.8xlarge
    
-   c7gd.12xlarge
    
-   c7gd.16xlarge
    
-   m7gd.medium
    
-   m7gd.large
    
-   m7gd.xlarge
    
-   m7gd.2xlarge
    
-   m7gd.4xlarge
    
-   m7gd.8xlarge
    
-   m7gd.12xlarge
    
-   m7gd.16xlarge
    
-   r7gd.medium
    
-   r7gd.large
    
-   r7gd.xlarge
    
-   r7gd.2xlarge
    
-   r7gd.4xlarge
    
-   r7gd.8xlarge
    
-   r7gd.12xlarge
    
-   r7gd.16xlarge
    
-   r7a.medium
    
-   r7a.large
    
-   r7a.xlarge
    
-   r7a.2xlarge
    
-   r7a.4xlarge
    
-   r7a.8xlarge
    
-   r7a.12xlarge
    
-   r7a.16xlarge
    
-   r7a.24xlarge
    
-   r7a.32xlarge
    
-   r7a.48xlarge
    
-   c7i.large
    
-   c7i.xlarge
    
-   c7i.2xlarge
    
-   c7i.4xlarge
    
-   c7i.8xlarge
    
-   c7i.12xlarge
    
-   c7i.16xlarge
    
-   c7i.24xlarge
    
-   c7i.48xlarge
    
-   mac2-m2pro.metal
    
-   r7iz.large
    
-   r7iz.xlarge
    
-   r7iz.2xlarge
    
-   r7iz.4xlarge
    
-   r7iz.8xlarge
    
-   r7iz.12xlarge
    
-   r7iz.16xlarge
    
-   r7iz.32xlarge
    
-   c7a.medium
    
-   c7a.large
    
-   c7a.xlarge
    
-   c7a.2xlarge
    
-   c7a.4xlarge
    
-   c7a.8xlarge
    
-   c7a.12xlarge
    
-   c7a.16xlarge
    
-   c7a.24xlarge
    
-   c7a.32xlarge
    
-   c7a.48xlarge
    
-   c7a.metal-48xl
    
-   r7a.metal-48xl
    
-   r7i.large
    
-   r7i.xlarge
    
-   r7i.2xlarge
    
-   r7i.4xlarge
    
-   r7i.8xlarge
    
-   r7i.12xlarge
    
-   r7i.16xlarge
    
-   r7i.24xlarge
    
-   r7i.48xlarge
    
-   dl2q.24xlarge
    
-   mac2-m2.metal
    
-   i4i.12xlarge
    
-   i4i.24xlarge
    
-   c7i.metal-24xl
    
-   c7i.metal-48xl
    
-   m7i.metal-24xl
    
-   m7i.metal-48xl
    
-   r7i.metal-24xl
    
-   r7i.metal-48xl
    
-   r7iz.metal-16xl
    
-   r7iz.metal-32xl
    
-   c7gd.metal
    
-   m7gd.metal
    
-   r7gd.metal
    
-   g6.xlarge
    
-   g6.2xlarge
    
-   g6.4xlarge
    
-   g6.8xlarge
    
-   g6.12xlarge
    
-   g6.16xlarge
    
-   g6.24xlarge
    
-   g6.48xlarge
    
-   gr6.4xlarge
    
-   gr6.8xlarge
    
-   c7i-flex.large
    
-   c7i-flex.xlarge
    
-   c7i-flex.2xlarge
    
-   c7i-flex.4xlarge
    
-   c7i-flex.8xlarge
    
-   u7i-12tb.224xlarge
    
-   u7in-16tb.224xlarge
    
-   u7in-24tb.224xlarge
    
-   u7in-32tb.224xlarge
    
-   u7ib-12tb.224xlarge
    
-   c7gn.metal
    
-   r8g.medium
    
-   r8g.large
    
-   r8g.xlarge
    
-   r8g.2xlarge
    
-   r8g.4xlarge
    
-   r8g.8xlarge
    
-   r8g.12xlarge
    
-   r8g.16xlarge
    
-   r8g.24xlarge
    
-   r8g.48xlarge
    
-   r8g.metal-24xl
    
-   r8g.metal-48xl
    
-   mac2-m1ultra.metal
    
-   g6e.xlarge
    
-   g6e.2xlarge
    
-   g6e.4xlarge
    
-   g6e.8xlarge
    
-   g6e.12xlarge
    
-   g6e.16xlarge
    
-   g6e.24xlarge
    
-   g6e.48xlarge
    
-   c8g.medium
    
-   c8g.large
    
-   c8g.xlarge
    
-   c8g.2xlarge
    
-   c8g.4xlarge
    
-   c8g.8xlarge
    
-   c8g.12xlarge
    
-   c8g.16xlarge
    
-   c8g.24xlarge
    
-   c8g.48xlarge
    
-   c8g.metal-24xl
    
-   c8g.metal-48xl
    
-   m8g.medium
    
-   m8g.large
    
-   m8g.xlarge
    
-   m8g.2xlarge
    
-   m8g.4xlarge
    
-   m8g.8xlarge
    
-   m8g.12xlarge
    
-   m8g.16xlarge
    
-   m8g.24xlarge
    
-   m8g.48xlarge
    
-   m8g.metal-24xl
    
-   m8g.metal-48xl
    
-   x8g.medium
    
-   x8g.large
    
-   x8g.xlarge
    
-   x8g.2xlarge
    
-   x8g.4xlarge
    
-   x8g.8xlarge
    
-   x8g.12xlarge
    
-   x8g.16xlarge
    
-   x8g.24xlarge
    
-   x8g.48xlarge
    
-   x8g.metal-24xl
    
-   x8g.metal-48xl
    
-   i7ie.large
    
-   i7ie.xlarge
    
-   i7ie.2xlarge
    
-   i7ie.3xlarge
    
-   i7ie.6xlarge
    
-   i7ie.12xlarge
    
-   i7ie.18xlarge
    
-   i7ie.24xlarge
    
-   i7ie.48xlarge
    
-   i8g.large
    
-   i8g.xlarge
    
-   i8g.2xlarge
    
-   i8g.4xlarge
    
-   i8g.8xlarge
    
-   i8g.12xlarge
    
-   i8g.16xlarge
    
-   i8g.24xlarge
    
-   i8g.metal-24xl
    
-   u7i-6tb.112xlarge
    
-   u7i-8tb.112xlarge
    
-   u7inh-32tb.480xlarge
    
-   p5e.48xlarge
    
-   p5en.48xlarge
    
-   f2.12xlarge
    
-   f2.48xlarge
    
-   trn2.48xlarge
    
-   c7i-flex.12xlarge
    
-   c7i-flex.16xlarge
    
-   m7i-flex.12xlarge
    
-   m7i-flex.16xlarge
    
-   i7ie.metal-24xl
    
-   i7ie.metal-48xl
    
-   i8g.48xlarge
    
-   c8gd.medium
    
-   c8gd.large
    
-   c8gd.xlarge
    
-   c8gd.2xlarge
    
-   c8gd.4xlarge
    
-   c8gd.8xlarge
    
-   c8gd.12xlarge
    
-   c8gd.16xlarge
    
-   c8gd.24xlarge
    
-   c8gd.48xlarge
    
-   c8gd.metal-24xl
    
-   c8gd.metal-48xl
    
-   i7i.large
    
-   i7i.xlarge
    
-   i7i.2xlarge
    
-   i7i.4xlarge
    
-   i7i.8xlarge
    
-   i7i.12xlarge
    
-   i7i.16xlarge
    
-   i7i.24xlarge
    
-   i7i.48xlarge
    
-   i7i.metal-24xl
    
-   i7i.metal-48xl
    
-   p6-b200.48xlarge
    
-   m8gd.medium
    
-   m8gd.large
    
-   m8gd.xlarge
    
-   m8gd.2xlarge
    
-   m8gd.4xlarge
    
-   m8gd.8xlarge
    
-   m8gd.12xlarge
    
-   m8gd.16xlarge
    
-   m8gd.24xlarge
    
-   m8gd.48xlarge
    
-   m8gd.metal-24xl
    
-   m8gd.metal-48xl
    
-   r8gd.medium
    
-   r8gd.large
    
-   r8gd.xlarge
    
-   r8gd.2xlarge
    
-   r8gd.4xlarge
    
-   r8gd.8xlarge
    
-   r8gd.12xlarge
    
-   r8gd.16xlarge
    
-   r8gd.24xlarge
    
-   r8gd.48xlarge
    
-   r8gd.metal-24xl
    
-   r8gd.metal-48xl
    
-   c8gn.medium
    
-   c8gn.large
    
-   c8gn.xlarge
    
-   c8gn.2xlarge
    
-   c8gn.4xlarge
    
-   c8gn.8xlarge
    
-   c8gn.12xlarge
    
-   c8gn.16xlarge
    
-   c8gn.24xlarge
    
-   c8gn.48xlarge
    
-   c8gn.metal-24xl
    
-   c8gn.metal-48xl
    
-   f2.6xlarge
    
-   p6e-gb200.36xlarge
    
-   g6f.large
    
-   g6f.xlarge
    
-   g6f.2xlarge
    
-   g6f.4xlarge
    
-   gr6f.4xlarge
    
-   p5.4xlarge
    
-   r8i.large
    
-   r8i.xlarge
    
-   r8i.2xlarge
    
-   r8i.4xlarge
    
-   r8i.8xlarge
    
-   r8i.12xlarge
    
-   r8i.16xlarge
    
-   r8i.24xlarge
    
-   r8i.32xlarge
    
-   r8i.48xlarge
    
-   r8i.96xlarge
    
-   r8i.metal-48xl
    
-   r8i.metal-96xl
    
-   r8i-flex.large
    
-   r8i-flex.xlarge
    
-   r8i-flex.2xlarge
    
-   r8i-flex.4xlarge
    
-   r8i-flex.8xlarge
    
-   r8i-flex.12xlarge
    
-   r8i-flex.16xlarge
    
-   m8i.large
    
-   m8i.xlarge
    
-   m8i.2xlarge
    
-   m8i.4xlarge
    
-   m8i.8xlarge
    
-   m8i.12xlarge
    
-   m8i.16xlarge
    
-   m8i.24xlarge
    
-   m8i.32xlarge
    
-   m8i.48xlarge
    
-   m8i.96xlarge
    
-   m8i.metal-48xl
    
-   m8i.metal-96xl
    
-   m8i-flex.large
    
-   m8i-flex.xlarge
    
-   m8i-flex.2xlarge
    
-   m8i-flex.4xlarge
    
-   m8i-flex.8xlarge
    
-   m8i-flex.12xlarge
    
-   m8i-flex.16xlarge
    
-   i8ge.large
    
-   i8ge.xlarge
    
-   i8ge.2xlarge
    
-   i8ge.3xlarge
    
-   i8ge.6xlarge
    
-   i8ge.12xlarge
    
-   i8ge.18xlarge
    
-   i8ge.24xlarge
    
-   i8ge.48xlarge
    
-   i8ge.metal-24xl
    
-   i8ge.metal-48xl
    
-   mac-m4.metal
    
-   mac-m4pro.metal
    
-   r8gn.medium
    
-   r8gn.large
    
-   r8gn.xlarge
    
-   r8gn.2xlarge
    
-   r8gn.4xlarge
    
-   r8gn.8xlarge
    
-   r8gn.12xlarge
    
-   r8gn.16xlarge
    
-   r8gn.24xlarge
    
-   r8gn.48xlarge
    
-   r8gn.metal-24xl
    
-   r8gn.metal-48xl
    
-   c8i.large
    
-   c8i.xlarge
    
-   c8i.2xlarge
    
-   c8i.4xlarge
    
-   c8i.8xlarge
    
-   c8i.12xlarge
    
-   c8i.16xlarge
    
-   c8i.24xlarge
    
-   c8i.32xlarge
    
-   c8i.48xlarge
    
-   c8i.96xlarge
    
-   c8i.metal-48xl
    
-   c8i.metal-96xl
    
-   c8i-flex.large
    
-   c8i-flex.xlarge
    
-   c8i-flex.2xlarge
    
-   c8i-flex.4xlarge
    
-   c8i-flex.8xlarge
    
-   c8i-flex.12xlarge
    
-   c8i-flex.16xlarge
    
-   r8gb.medium
    
-   r8gb.large
    
-   r8gb.xlarge
    
-   r8gb.2xlarge
    
-   r8gb.4xlarge
    
-   r8gb.8xlarge
    
-   r8gb.12xlarge
    
-   r8gb.16xlarge
    
-   r8gb.24xlarge
    
-   r8gb.metal-24xl
    
-   m8a.medium
    
-   m8a.large
    
-   m8a.xlarge
    
-   m8a.2xlarge
    
-   m8a.4xlarge
    
-   m8a.8xlarge
    
-   m8a.12xlarge
    
-   m8a.16xlarge
    
-   m8a.24xlarge
    
-   m8a.48xlarge
    
-   m8a.metal-24xl
    
-   m8a.metal-48xl
    
-   trn2.3xlarge
    
-   r8a.medium
    
-   r8a.large
    
-   r8a.xlarge
    
-   r8a.2xlarge
    
-   r8a.4xlarge
    
-   r8a.8xlarge
    
-   r8a.12xlarge
    
-   r8a.16xlarge
    
-   r8a.24xlarge
    
-   r8a.48xlarge
    
-   r8a.metal-24xl
    
-   r8a.metal-48xl
    
-   p6-b300.48xlarge
    
-   c8a.medium
    
-   c8a.large
    
-   c8a.xlarge
    
-   c8a.2xlarge
    
-   c8a.4xlarge
    
-   c8a.8xlarge
    
-   c8a.12xlarge
    
-   c8a.16xlarge
    
-   c8a.24xlarge
    
-   c8a.48xlarge
    
-   c8a.metal-24xl
    
-   c8a.metal-48xl
    
-   c8gb.12xlarge
    
-   c8gb.16xlarge
    
-   c8gb.24xlarge
    
-   c8gb.2xlarge
    
-   c8gb.4xlarge
    
-   c8gb.8xlarge
    
-   c8gb.large
    
-   c8gb.medium
    
-   c8gb.metal-24xl
    
-   c8gb.xlarge
    
-   c8gb.48xlarge
    
-   c8gb.metal-48xl
    
-   m8gb.12xlarge
    
-   m8gb.16xlarge
    
-   m8gb.24xlarge
    
-   m8gb.2xlarge
    
-   m8gb.4xlarge
    
-   m8gb.8xlarge
    
-   m8gb.large
    
-   m8gb.medium
    
-   m8gb.xlarge
    
-   m8gb.48xlarge
    
-   m8gb.metal-24xl
    
-   m8gb.metal-48xl
    
-   m8gn.12xlarge
    
-   m8gn.16xlarge
    
-   m8gn.24xlarge
    
-   m8gn.2xlarge
    
-   m8gn.48xlarge
    
-   m8gn.4xlarge
    
-   m8gn.8xlarge
    
-   m8gn.large
    
-   m8gn.medium
    
-   m8gn.xlarge
    
-   m8gn.metal-24xl
    
-   m8gn.metal-48xl
    
-   x8aedz.12xlarge
    
-   x8aedz.24xlarge
    
-   x8aedz.3xlarge
    
-   x8aedz.6xlarge
    
-   x8aedz.large
    
-   x8aedz.metal-12xl
    
-   x8aedz.metal-24xl
    
-   x8aedz.xlarge
    
-   m8azn.medium
    
-   m8azn.large
    
-   m8azn.xlarge
    
-   m8azn.3xlarge
    
-   m8azn.6xlarge
    
-   m8azn.12xlarge
    
-   m8azn.24xlarge
    
-   m8azn.metal-12xl
    
-   m8azn.metal-24xl
    
-   x8i.large
    
-   x8i.xlarge
    
-   x8i.2xlarge
    
-   x8i.4xlarge
    
-   x8i.8xlarge
    
-   x8i.12xlarge
    
-   x8i.16xlarge
    
-   x8i.24xlarge
    
-   x8i.32xlarge
    
-   x8i.48xlarge
    
-   x8i.64xlarge
    
-   x8i.96xlarge
    
-   x8i.metal-48xl
    
-   x8i.metal-96xl
    
-   mac-m4max.metal
    
-   g7e.2xlarge
    
-   g7e.4xlarge
    
-   g7e.8xlarge
    
-   g7e.12xlarge
    
-   g7e.24xlarge
    
-   g7e.48xlarge
    
-   r8id.large
    
-   r8id.xlarge
    
-   r8id.2xlarge
    
-   r8id.4xlarge
    
-   r8id.8xlarge
    
-   r8id.12xlarge
    
-   r8id.16xlarge
    
-   r8id.24xlarge
    
-   r8id.32xlarge
    
-   r8id.48xlarge
    
-   r8id.96xlarge
    
-   r8id.metal-48xl
    
-   r8id.metal-96xl
    
-   c8id.large
    
-   c8id.xlarge
    
-   c8id.2xlarge
    
-   c8id.4xlarge
    
-   c8id.8xlarge
    
-   c8id.12xlarge
    
-   c8id.16xlarge
    
-   c8id.24xlarge
    
-   c8id.32xlarge
    
-   c8id.48xlarge
    
-   c8id.96xlarge
    
-   c8id.metal-48xl
    
-   c8id.metal-96xl
    
-   m8id.large
    
-   m8id.xlarge
    
-   m8id.2xlarge
    
-   m8id.4xlarge
    
-   m8id.8xlarge
    
-   m8id.12xlarge
    
-   m8id.16xlarge
    
-   m8id.24xlarge
    
-   m8id.32xlarge
    
-   m8id.48xlarge
    
-   m8id.96xlarge
    
-   m8id.metal-48xl
    
-   m8id.metal-96xl
    
-   hpc8a.96xlarge
    
-   c8in.large
    
-   c8in.xlarge
    
-   c8in.2xlarge
    
-   c8in.4xlarge
    
-   c8in.8xlarge
    
-   c8in.12xlarge
    
-   c8in.16xlarge
    
-   c8in.24xlarge
    
-   c8in.32xlarge
    
-   c8in.48xlarge
    
-   c8in.96xlarge
    
-   c8in.metal-48xl
    
-   c8in.metal-96xl
    
-   c8ib.large
    
-   c8ib.xlarge
    
-   c8ib.2xlarge
    
-   c8ib.4xlarge
    
-   c8ib.8xlarge
    
-   c8ib.12xlarge
    
-   c8ib.16xlarge
    
-   c8ib.24xlarge
    
-   c8ib.32xlarge
    
-   c8ib.48xlarge
    
-   c8ib.96xlarge
    
-   c8ib.metal-48xl
    
-   c8ib.metal-96xl
    
-   r8in.large
    
-   r8in.xlarge
    
-   r8in.2xlarge
    
-   r8in.4xlarge
    
-   r8in.8xlarge
    
-   r8in.12xlarge
    
-   r8in.16xlarge
    
-   r8in.24xlarge
    
-   r8in.32xlarge
    
-   r8in.48xlarge
    
-   r8in.96xlarge
    
-   r8ib.large
    
-   r8ib.xlarge
    
-   r8ib.2xlarge
    
-   r8ib.4xlarge
    
-   r8ib.8xlarge
    
-   r8ib.12xlarge
    
-   r8ib.16xlarge
    
-   r8ib.24xlarge
    
-   r8ib.32xlarge
    
-   r8ib.48xlarge
    
-   r8ib.96xlarge
    
-   m8in.large
    
-   m8in.xlarge
    
-   m8in.2xlarge
    
-   m8in.4xlarge
    
-   m8in.8xlarge
    
-   m8in.12xlarge
    
-   m8in.16xlarge
    
-   m8in.24xlarge
    
-   m8in.32xlarge
    
-   m8in.48xlarge
    
-   m8in.96xlarge
    
-   m8ib.large
    
-   m8ib.xlarge
    
-   m8ib.2xlarge
    
-   m8ib.4xlarge
    
-   m8ib.8xlarge
    
-   m8ib.12xlarge
    
-   m8ib.16xlarge
    
-   m8ib.24xlarge
    
-   m8ib.32xlarge
    
-   m8ib.48xlarge
    
-   m8ib.96xlarge
    
-   m8ine.large
    
-   m8ine.xlarge
    
-   m8ine.2xlarge
    
-   m8ine.4xlarge
    
-   m8ine.8xlarge
    
-   m8ine.12xlarge
    
-   c8ine.large
    
-   c8ine.xlarge
    
-   c8ine.2xlarge
    
-   c8ine.4xlarge
    
-   c8ine.8xlarge
    
-   c8ine.12xlarge
    
-   m8idn.large
    
-   m8idn.xlarge
    
-   m8idn.2xlarge
    
-   m8idn.4xlarge
    
-   m8idn.8xlarge
    
-   m8idn.12xlarge
    
-   m8idn.16xlarge
    
-   m8idn.24xlarge
    
-   m8idn.32xlarge
    
-   m8idn.48xlarge
    
-   m8idn.96xlarge
    
-   r8idn.large
    
-   r8idn.xlarge
    
-   r8idn.2xlarge
    
-   r8idn.4xlarge
    
-   r8idn.8xlarge
    
-   r8idn.12xlarge
    
-   r8idn.16xlarge
    
-   r8idn.24xlarge
    
-   r8idn.32xlarge
    
-   r8idn.48xlarge
    
-   r8idn.96xlarge
    
-   m8idb.large
    
-   m8idb.xlarge
    
-   m8idb.2xlarge
    
-   m8idb.4xlarge
    
-   m8idb.8xlarge
    
-   m8idb.12xlarge
    
-   m8idb.16xlarge
    
-   m8idb.24xlarge
    
-   m8idb.32xlarge
    
-   m8idb.48xlarge
    
-   m8idb.96xlarge
    
-   r8idb.large
    
-   r8idb.xlarge
    
-   r8idb.2xlarge
    
-   r8idb.4xlarge
    
-   r8idb.8xlarge
    
-   r8idb.12xlarge
    
-   r8idb.16xlarge
    
-   r8idb.24xlarge
    
-   r8idb.32xlarge
    
-   r8idb.48xlarge
    
-   r8idb.96xlarge
    
-   mac-m3ultra.metal
    
-   m9g.large
    
-   m9g.xlarge
    
-   m9g.2xlarge
    
-   m9g.4xlarge
    
-   m9g.8xlarge
    
-   m9g.12xlarge
    
-   m9g.16xlarge
    
-   m9g.24xlarge
    
-   m9g.48xlarge
    
-   m9g.metal-24xl
    
-   m9g.metal-48xl
    
-   m9gd.large
    
-   m9gd.xlarge
    
-   m9gd.2xlarge
    
-   m9gd.4xlarge
    
-   m9gd.8xlarge
    
-   m9gd.12xlarge
    
-   m9gd.16xlarge
    
-   m9gd.24xlarge
    
-   m9gd.48xlarge
    
-   m9gd.metal-24xl
    
-   m9gd.metal-48xl
    
-   r8in.metal-48xl
    
-   r8in.metal-96xl
    
-   r8ib.metal-48xl
    
-   r8ib.metal-96xl
    
-   r8idn.metal-48xl
    
-   r8idn.metal-96xl
    
-   r8idb.metal-48xl
    
-   r8idb.metal-96xl
    
-   m8in.metal-48xl
    
-   m8in.metal-96xl
    
-   m8ib.metal-48xl
    
-   m8ib.metal-96xl
    
-   m8idn.metal-48xl
    
-   m8idn.metal-96xl
    
-   m8idb.metal-48xl
    
-   m8idb.metal-96xl
    
-   g7.2xlarge
    
-   g7.4xlarge
    
-   g7.8xlarge
    
-   g7.12xlarge
    
-   g7.24xlarge
    
-   g7.48xlarge
    
-   c9g.medium
    
-   c9g.large
    
-   c9g.xlarge
    
-   c9g.2xlarge
    
-   c9g.4xlarge
    
-   c9g.8xlarge
    
-   c9g.12xlarge
    
-   c9g.16xlarge
    
-   c9g.24xlarge
    
-   c9g.48xlarge
    
-   c9g.metal-48xl
    
-   c9gd.medium
    
-   c9gd.large
    
-   c9gd.xlarge
    
-   c9gd.2xlarge
    
-   c9gd.4xlarge
    
-   c9gd.8xlarge
    
-   c9gd.12xlarge
    
-   c9gd.16xlarge
    
-   c9gd.24xlarge
    
-   c9gd.48xlarge
    
-   c9gd.metal-48xl
    
-   r9g.medium
    
-   r9g.large
    
-   r9g.xlarge
    
-   r9g.2xlarge
    
-   r9g.4xlarge
    
-   r9g.8xlarge
    
-   r9g.12xlarge
    
-   r9g.16xlarge
    
-   r9g.24xlarge
    
-   r9g.48xlarge
    
-   r9g.metal-48xl
    
-   r9gd.medium
    
-   r9gd.large
    
-   r9gd.xlarge
    
-   r9gd.2xlarge
    
-   r9gd.4xlarge
    
-   r9gd.8xlarge
    
-   r9gd.12xlarge
    
-   r9gd.16xlarge
    
-   r9gd.24xlarge
    
-   r9gd.48xlarge
    
-   r9gd.metal-48xl
    
-   m9g.medium
    
-   t8i.nano
    
-   t8i.micro
    
-   t8i.small
    
-   t8i.medium
    
-   i8g.metal-48xl
    
-   r8gb.48xlarge
    
-   r8gb.metal-48xl
    
-   m9gd.medium
    
-   trn2u.48xlarge
    
-   null
    





 |  | InstanceType |
| **CamelAwsEC2Operation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#OPERATION) | 

The operation that the producer performs. This header replaces the operation option.

Enum values:

-   createAndRunInstances
    
-   startInstances
    
-   stopInstances
    
-   terminateInstances
    
-   describeInstances
    
-   describeInstancesStatus
    
-   rebootInstances
    
-   monitorInstances
    
-   unmonitorInstances
    
-   createTags
    
-   deleteTags
    





 |  | AWS2EC2Operations |
| **CamelAwsEC2InstanceMinCount** (producer) Constant: [`INSTANCE_MIN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_MIN_COUNT) | The minimum number of instances to launch, for createAndRunInstances, which requires it. If EC2 cannot launch this many instances, it launches none. |  | Integer |
| **CamelAwsEC2InstanceMaxCount** (producer) Constant: [`INSTANCE_MAX_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_MAX_COUNT) | The maximum number of instances to launch, for createAndRunInstances, which requires it. If EC2 cannot launch this many instances, it launches as many as it can above the minimum. |  | Integer |
| **CamelAwsEC2InstanceMonitoring** (producer) Constant: [`INSTANCE_MONITORING`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_MONITORING) | Whether detailed monitoring is enabled for the instances that createAndRunInstances launches. If not set, EC2 enables basic monitoring only. |  | Boolean |
| **CamelAwsEC2InstanceKernelId** (producer) Constant: [`INSTANCE_KERNEL_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_KERNEL_ID) | The ID of the kernel of the instances that createAndRunInstances launches. |  | String |
| **CamelAwsEC2InstanceEbsOptimized** (producer) Constant: [`INSTANCE_EBS_OPTIMIZED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_EBS_OPTIMIZED) | Whether the instances that createAndRunInstances launches are optimized for Amazon EBS I/O. Not every instance type supports it, and it can cost extra. |  | Boolean |
| **CamelAwsEC2InstanceSecurityGroups** (producer) Constant: [`INSTANCE_SECURITY_GROUPS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCE_SECURITY_GROUPS) | The names of the security groups of the instances that createAndRunInstances launches, as a Collection of String. EC2 accepts group names only in the default VPC; for another VPC, use pojoRequest with the security group IDs in the RunInstancesRequest. If not set, EC2 uses the default security group. |  | Collection |
| **CamelAwsEC2InstancesIds** (producer) Constant: [`INSTANCES_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCES_IDS) | The IDs of the instances, as a Collection of String or as a String of IDs separated by commas. startInstances, stopInstances, terminateInstances, rebootInstances, monitorInstances and unmonitorInstances require it, and describeInstances and describeInstancesStatus filter by it when it is set. createTags and deleteTags require it too, as the IDs of the resources to tag, which can be any EC2 resources. |  | Collection |
| **CamelAwsEC2InstancesKeyPair** (producer) Constant: [`INSTANCES_KEY_PAIR`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCES_KEY_PAIR) | The name of the key pair of the instances that createAndRunInstances launches. |  | String |
| **CamelAwsEC2InstancesClientToken** (producer) Constant: [`INSTANCES_CLIENT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCES_CLIENT_TOKEN) | A unique, case-sensitive token that makes createAndRunInstances idempotent: EC2 does not launch the instances again for a retry with the same token. |  | String |
| **CamelAwsEC2InstancesPlacement** (producer) Constant: [`INSTANCES_PLACEMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCES_PLACEMENT) | The placement of the instances that createAndRunInstances launches, such as the Availability Zone. |  | Placement |
| **CamelAwsEC2InstancesTags** (producer) Constant: [`INSTANCES_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#INSTANCES_TAGS) | The tags, as a Collection of Tag, that createTags adds to the resources in CamelAwsEC2InstancesIds, or that deleteTags removes from them. Both operations require it. |  | Collection |
| **CamelAwsEC2SubnetId** (producer) Constant: [`SUBNET_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#SUBNET_ID) | The ID of the subnet to launch the instances into, for createAndRunInstances. |  | String |
| **CamelAwsEC2NextToken** (describeInstances describeInstancesStatus) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#NEXT_TOKEN) | The pagination token of describeInstances and describeInstancesStatus. The producer reads it as the token of the page to return, and sets it on the result to the token of the next page, which has no value on the last page. |  | String |
| **CamelAwsEC2MaxResults** (describeInstances describeInstancesStatus) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#MAX_RESULTS) | The maximum number of results in one page of describeInstances and describeInstancesStatus, from 5 to 1000. EC2 does not accept it together with the IDs of CamelAwsEC2InstancesIds. |  | Integer |
| **CamelAwsEC2IsTruncated** (describeInstances describeInstancesStatus) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ec2/latest/org/apache/camel/component/aws2/ec2/AWS2EC2Constants.html#IS_TRUNCATED) | Whether describeInstances or describeInstancesStatus has more results, which is when the result has a token of the next page in CamelAwsEC2NextToken. The producer sets it. |  | Boolean |

## Message Body

The message body at each side of the AWS Elastic Compute Cloud (EC2) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the ids of the instances in CamelAwsEC2InstancesIds as a Collection. With pojoRequest=true the request of the AWS SDK for the operation, such as a DescribeInstancesRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `unknown` | 

The response of the AWS SDK for the operation, such as a RunInstancesResponse for createAndRunInstances; rebootInstances keeps the body.

-   With `operation=createAndRunInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.RunInstancesResponse`)
    
-   With `operation=startInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.StartInstancesResponse`)
    
-   With `operation=stopInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.StopInstancesResponse`)
    
-   With `operation=terminateInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.TerminateInstancesResponse`)
    
-   With `operation=describeInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.DescribeInstancesResponse`)
    
-   With `operation=describeInstancesStatus`: `pojo` (`software.amazon.awssdk.services.ec2.model.DescribeInstanceStatusResponse`)
    
-   With `operation=rebootInstances`: `unchanged`
    
-   With `operation=monitorInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.MonitorInstancesResponse`)
    
-   With `operation=unmonitorInstances`: `pojo` (`software.amazon.awssdk.services.ec2.model.UnmonitorInstancesResponse`)
    
-   With `operation=createTags`: `pojo` (`software.amazon.awssdk.services.ec2.model.CreateTagsResponse`)
    
-   With `operation=deleteTags`: `pojo` (`software.amazon.awssdk.services.ec2.model.DeleteTagsResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).