# AWS MQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, look at, restart and delete the message brokers of Amazon MQ. They are ActiveMQ or RabbitMQ brokers that AWS runs for you.

> **Note**
> This component does not send or receive messages. For this, use [ActiveMQ 6.x](activemq6-component.md), [ActiveMQ 5.x](activemq-component.md) or [RabbitMQ](spring-rabbitmq-component.md) with the address of your broker.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-mq.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-mq.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-mq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-mq-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-mq</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-mq` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (15) | [Message Body](#_generated_body)

## Example

This route shows if a broker runs:

**Java**

```java
from("direct:state")
    .setHeader("CamelAwsMQBrokerID",
        constant("b-1234a5b6-78cd-901e-2fgh-3i45j6k178l9"))
    .to("aws2-mq:shop?operation=describeBroker")
    .log("The broker is ${header.CamelAwsMQBrokerState}");
```

**XML**

```xml
<route>
  <from uri="direct:state"/>
  <setHeader name="CamelAwsMQBrokerID">
    <constant>b-1234a5b6-78cd-901e-2fgh-3i45j6k178l9</constant>
  </setHeader>
  <to uri="aws2-mq:shop?operation=describeBroker"/>
  <log message="The broker is ${header.CamelAwsMQBrokerState}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:state
      steps:
        - setHeader:
            name: CamelAwsMQBrokerID
            expression:
              constant:
                expression: b-1234a5b6-78cd-901e-2fgh-3i45j6k178l9
        - to:
            uri: aws2-mq:shop
            parameters:
              operation: describeBroker
        - log:
            message: "The broker is ${header.CamelAwsMQBrokerState}"
```

It is `RUNNING` when the broker is ready. Each operation needs the ID of the broker, and not its name. `listBrokers` shows both. The word `shop` after the colon is only a label.

## Create a Broker

_Java-only: the users are objects of the AWS library_

```java
from("direct:newBroker")
    .setHeader("CamelAwsMQBrokerName", constant("orders"))
    .setHeader("CamelAwsMQBrokerEngine", constant("ACTIVEMQ"))
    .setHeader("CamelAwsMQBrokerEngineVersion", constant("5.19"))
    .setHeader("CamelAwsMQBrokerDeploymentMode", constant("SINGLE_INSTANCE"))
    .setHeader("CamelAwsMQBrokerInstanceType", constant("mq.m5.large"))
    .setHeader("CamelAwsMQBrokerPubliclyAccessible", constant(false))
    .process(e -> e.getMessage().setHeader("CamelAwsMQBrokerUsers",
        List.of(User.builder()
            .username("camel")
            .password(e.getContext().resolvePropertyPlaceholders("{{mq.password}}"))
            .build())))
    .to("aws2-mq:shop?operation=createBroker")
    .log("New broker ${header.CamelAwsMQBrokerID}");
```

It takes a while until the broker is ready, and it costs money from then on. Keep the password in a [vault](../../manual/vaults.md).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-mq.use-default-credentials-provider = true
camel.component.aws2-mq.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `mq:DescribeBroker`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsMQOperation`. The names of all headers start with `CamelAwsMQ`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `listBrokers` | Lists the brokers | `MaxResults`, `NextToken` |
| `describeBroker` | Shows a broker | `BrokerID` |
| `createBroker` | Creates a broker | `BrokerName`, `BrokerEngine`, `BrokerEngineVersion`, `BrokerDeploymentMode`, `BrokerInstanceType`, `BrokerUsers`, `BrokerPubliclyAccessible` |
| `rebootBroker` | Restarts a broker | `BrokerID` |
| `updateBroker` | Gives a broker another configuration, from the next restart on | `BrokerID`, `ConfigurationID` |
| `deleteBroker` | Deletes a broker | `BrokerID` |

`CamelAwsMQConfigurationID` is a `ConfigurationId` object of the AWS library, with the ID and the revision. `createBroker` and `describeBroker` also put the ARN of the broker into the header `CamelAwsMQBrokerArn`.

A list comes in pages. When the header `CamelAwsMQIsTruncated` is `true`, there is a next page, and `CamelAwsMQNextToken` has its token. Call the same operation again to get it. Set the size of a page with `CamelAwsMQMaxResults`.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:newVersion")
    .setBody(constant(UpdateBrokerRequest.builder()
        .brokerId("b-1234a5b6-78cd-901e-2fgh-3i45j6k178l9")
        .engineVersion("5.19")
        .autoMinorVersionUpgrade(true)
        .build()))
    .to("aws2-mq:shop?operation=updateBroker&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS MQ endpoint is configured using URI syntax:

```
aws2-mq:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to Amazon MQ. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsMQOperation header replaces this option.

Enum values:

-   listBrokers
    
-   createBroker
    
-   deleteBroker
    
-   rebootBroker
    
-   updateBroker
    
-   describeBroker
    





 |  | MQ2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateBrokerRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon MQ, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **amazonMqClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.mq.MqClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | MqClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon MQ connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon MQ connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon MQ uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon MQ trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-mq.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | MQ2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsMQOperation header replaces this option.

Enum values:

-   listBrokers
    
-   createBroker
    
-   deleteBroker
    
-   rebootBroker
    
-   updateBroker
    
-   describeBroker
    





 |  | MQ2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a CreateBrokerRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon MQ, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **amazonMqClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.mq.MqClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | MqClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon MQ connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon MQ connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon MQ uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon MQ trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS MQ component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsMQOperation** (all) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listBrokers
    
-   createBroker
    
-   deleteBroker
    
-   rebootBroker
    
-   updateBroker
    
-   describeBroker
    





 |  | MQ2Operations |
| **CamelAwsMQMaxResults** (listBrokers) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#MAX_RESULTS) | The maximum number of brokers in one page of listBrokers. Amazon MQ accepts a value from 5 to 100, and returns 20 brokers per page when it is not set. |  | Integer |
| **CamelAwsMQBrokerName** (createBroker) Constant: [`BROKER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_NAME) | The name of the broker that createBroker creates, which createBroker requires. Amazon MQ requires a name that is unique in the AWS account, 1 to 50 characters long, with only letters, digits, dashes and underscores. |  | String |
| **CamelAwsMQBrokerEngine** (createBroker) Constant: [`BROKER_ENGINE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_ENGINE) | The engine of the broker that createBroker creates: ACTIVEMQ or RABBITMQ, in upper case. createBroker requires it. |  | String |
| **CamelAwsMQBrokerEngineVersion** (createBroker) Constant: [`BROKER_ENGINE_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_ENGINE_VERSION) | The version of the engine of the broker that createBroker creates, which must be a version that Amazon MQ supports for the engine of the CamelAwsMQBrokerEngine header. When not set, Amazon MQ uses the latest version of the engine. |  | String |
| **CamelAwsMQBrokerID** (createBroker deleteBroker rebootBroker updateBroker describeBroker) Constant: [`BROKER_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_ID) | The ID of the broker that deleteBroker, rebootBroker, updateBroker and describeBroker act on, which they require. createBroker sets it to the ID of the new broker. |  | String |
| **CamelAwsMQConfigurationID** (updateBroker) Constant: [`CONFIGURATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#CONFIGURATION_ID) | The configuration that updateBroker applies to the broker: a ConfigurationId of the AWS SDK, with the ID and optionally the revision of the configuration, or the ID of the configuration as a String. updateBroker requires it. |  | ConfigurationId |
| **CamelAwsMQBrokerDeploymentMode** (createBroker) Constant: [`BROKER_DEPLOYMENT_MODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_DEPLOYMENT_MODE) | The deployment mode of the broker that createBroker creates: SINGLE\_INSTANCE, ACTIVE\_STANDBY\_MULTI\_AZ for ActiveMQ, or CLUSTER\_MULTI\_AZ for RabbitMQ. createBroker requires it. |  | String |
| **CamelAwsMQBrokerInstanceType** (createBroker) Constant: [`BROKER_INSTANCE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_INSTANCE_TYPE) | The instance type of the broker that createBroker creates, such as mq.t3.micro or mq.m5.large. createBroker requires it. |  | String |
| **CamelAwsMQBrokerUsers** (createBroker) Constant: [`BROKER_USERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_USERS) | The users of the broker that createBroker creates, as a List of User of the AWS SDK, each with a username and a password. When not set, the request has no users, which Amazon MQ accepts for a broker with OAuth 2.0 and rejects for a broker that needs a user. A RabbitMQ broker accepts one administrative user. |  | List |
| **CamelAwsMQBrokerPubliclyAccessible** (createBroker) Constant: [`BROKER_PUBLICLY_ACCESSIBLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_PUBLICLY_ACCESSIBLE) | Whether applications outside the VPC of the broker that createBroker creates can connect to it. When not set, createBroker creates a broker that is not publicly accessible. | false | Boolean |
| **CamelAwsMQNextToken** (listBrokers) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#NEXT_TOKEN) | The token of a page of listBrokers. listBrokers reads it to return that page instead of the first one, and sets it to the token of the next page, which has no value on the last page. |  | String |
| **CamelAwsMQIsTruncated** (listBrokers) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#IS_TRUNCATED) | Whether listBrokers has more brokers after the returned page, that is whether the CamelAwsMQNextToken header has a value. |  | Boolean |
| **CamelAwsMQBrokerArn** (createBroker describeBroker) Constant: [`BROKER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_ARN) | The Amazon Resource Name (ARN) of the broker that createBroker created or describeBroker described. |  | String |
| **CamelAwsMQBrokerState** (describeBroker) Constant: [`BROKER_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-mq/latest/org/apache/camel/component/aws2/mq/MQ2Constants.html#BROKER_STATE) | The state of the broker that describeBroker described, such as RUNNING, CREATION\_IN\_PROGRESS, REBOOT\_IN\_PROGRESS or CRITICAL\_ACTION\_REQUIRED. |  | String |

## Message Body

The message body at each side of the AWS MQ component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the id of the broker in CamelAwsMQBrokerID, and the users of createBroker as a List of the User of the AWS SDK. With pojoRequest=true the request of the AWS SDK for the operation, such as a ListBrokersRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the ListBrokersResponse of listBrokers, with the token of the next page in a header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).