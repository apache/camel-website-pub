# AWS MQ

**Since Camel 3.1**

**Only producer is supported**

The AWS2 MQ component supports create, run, start, stop and terminate [AWS MQ](https://aws.amazon.com/amazon-mq/) instances.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon MQ. More information is available at [Amazon MQ](https://aws.amazon.com/amazon-mq/).

## URI Format

aws2-mq://label\[?options\]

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

The AWS MQ component supports the following options which are listed below.

   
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

## Endpoint Options

The AWS MQ endpoint is configured using URI syntax:

aws2-mq:label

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

Required MQ component options

You have to provide the amazonMqClient in the Registry or your accessKey and secretKey to access the [Amazon MQ](https://aws.amazon.com/amazon-mq/) service.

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

### MQ Producer operations

Camel-AWS MQ component provides the following operation on the producer side:

-   listBrokers
    
-   createBroker
    
-   deleteBroker
    
-   rebootBroker
    
-   updateBroker
    
-   describeBroker
    

## Examples

### Producer Examples

-   listBrokers: this operation will list the available MQ Brokers in AWS
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:listBrokers")
    .to("aws2-mq://test?amazonMqClient=#amazonMqClient&operation=listBrokers");
```

```xml
<route>
  <from uri="direct:listBrokers"/>
  <to uri="aws2-mq://test?amazonMqClient=#amazonMqClient&amp;operation=listBrokers"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:listBrokers
      steps:
        - to:
            uri: aws2-mq://test
            parameters:
              amazonMqClient: "#amazonMqClient"
              operation: listBrokers
```

-   createBroker: this operation will create an MQ Broker in AWS
    

_Java-only: uses AWS SDK enum types and `User` builder_

```java
from("direct:createBroker")
    .process(exchange -> {
        exchange.getIn().setHeader("CamelAwsMQBrokerName", "test");
        exchange.getIn().setHeader("CamelAwsMQBrokerDeploymentMode", DeploymentMode.SINGLE_INSTANCE);
        exchange.getIn().setHeader("CamelAwsMQBrokerInstanceType", "mq.t2.micro");
        exchange.getIn().setHeader("CamelAwsMQBrokerEngine", EngineType.ACTIVEMQ.name());
        exchange.getIn().setHeader("CamelAwsMQBrokerEngineVersion", "5.15.6");
        exchange.getIn().setHeader("CamelAwsMQBrokerPubliclyAccessible", false);
        exchange.getIn().setHeader("CamelAwsMQBrokerUsers",
            List.of(User.builder().username("camel").password("camelpwd").build()));
    })
    .to("aws2-mq://test?amazonMqClient=#amazonMqClient&operation=createBroker");
```

The `CamelAwsMQBrokerEngineVersion` and `CamelAwsMQBrokerUsers` headers are optional. Without the engine version, Amazon MQ uses the latest version of the engine. Without users, the request has no users, which Amazon MQ accepts for a broker with OAuth 2.0 and rejects for a broker that needs a user.

-   deleteBroker: this operation will delete an MQ Broker in AWS
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:deleteBroker")
    .setHeader("CamelAwsMQBrokerID", constant("123"))
    .to("aws2-mq://test?amazonMqClient=#amazonMqClient&operation=deleteBroker");
```

```xml
<route>
    <from uri="direct:deleteBroker"/>
    <setHeader name="CamelAwsMQBrokerID">
        <constant>123</constant>
    </setHeader>
    <to uri="aws2-mq://test?amazonMqClient=#amazonMqClient&amp;operation=deleteBroker"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:deleteBroker
      steps:
        - setHeader:
            name: CamelAwsMQBrokerID
            constant: "123"
        - to:
            uri: aws2-mq://test
            parameters:
              amazonMqClient: "#amazonMqClient"
              operation: deleteBroker
```

-   rebootBroker: this operation will reboot an MQ Broker in AWS
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:rebootBroker")
    .setHeader("CamelAwsMQBrokerID", constant("123"))
    .to("aws2-mq://test?amazonMqClient=#amazonMqClient&operation=rebootBroker");
```

```xml
<route>
    <from uri="direct:rebootBroker"/>
    <setHeader name="CamelAwsMQBrokerID">
        <constant>123</constant>
    </setHeader>
    <to uri="aws2-mq://test?amazonMqClient=#amazonMqClient&amp;operation=rebootBroker"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:rebootBroker
      steps:
        - setHeader:
            name: CamelAwsMQBrokerID
            constant: "123"
        - to:
            uri: aws2-mq://test
            parameters:
              amazonMqClient: "#amazonMqClient"
              operation: rebootBroker
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as the body. In AWS MQ, there are multiple operations you can submit, as an example for List brokers request, you can do something like:

_Java-only: uses AWS SDK POJO request builder as message body_

```java
from("direct:aws2-mq")
     .setBody(ListBrokersRequest.builder().maxResults(10).build())
     .to("aws2-mq://test?amazonMqClient=#amazonMqClient&operation=listBrokers&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-mq</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.