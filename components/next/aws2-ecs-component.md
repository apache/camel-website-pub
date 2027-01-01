# AWS Elastic Container Service (ECS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, look at and delete the clusters of Amazon ECS. A cluster is a group of containers that belong together.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-ecs.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-ecs.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-ecs</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-ecs-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-ecs</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-ecs` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Example

This route shows the state of a cluster:

**Java**

```java
from("direct:state")
    .setHeader("CamelAwsECSClusterName", constant("shop"))
    .to("aws2-ecs:shop?operation=describeCluster")
    .log("The cluster is ${body.clusters[0].status}");
```

**XML**

```xml
<route>
  <from uri="direct:state"/>
  <setHeader name="CamelAwsECSClusterName">
    <constant>shop</constant>
  </setHeader>
  <to uri="aws2-ecs:shop?operation=describeCluster"/>
  <log message="The cluster is ${body.clusters[0].status}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:state
      steps:
        - setHeader:
            name: CamelAwsECSClusterName
            expression:
              constant:
                expression: shop
        - to:
            uri: aws2-ecs:shop
            parameters:
              operation: describeCluster
        - log:
            message: "The cluster is ${body.clusters[0].status}"
```

It is `ACTIVE` when the cluster is ready. The word `shop` after the colon is only a label.

> **Note**
> This component manages only the clusters, and not the services and tasks in them. To start a task in ECS, use [AWS EventBridge](aws2-eventbridge-component.md) with a rule that has your task as its target.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-ecs.use-default-credentials-provider = true
camel.component.aws2-ecs.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `ecs:DescribeClusters`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsECSOperation`. The names of all headers start with `CamelAwsECS`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `listClusters` | Lists the clusters | `MaxResults`, `NextToken` |
| `describeCluster` | Shows a cluster | `ClusterName` |
| `createCluster` | Creates a cluster | `ClusterName` |
| `deleteCluster` | Deletes a cluster | `ClusterName` |

After all but `listClusters`, the ARN of the cluster is in the header `CamelAwsECSClusterArn`.

A list comes in pages. When the header `CamelAwsECSIsTruncated` is `true`, there is a next page, and `CamelAwsECSNextToken` has its token. Call the same operation again to get it. Set the size of a page with `CamelAwsECSMaxResults`.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:newCluster")
    .setBody(constant(CreateClusterRequest.builder()
        .clusterName("shop")
        .capacityProviders("FARGATE", "FARGATE_SPOT")
        .build()))
    .to("aws2-ecs:shop?operation=createCluster&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Elastic Container Service (ECS) endpoint is configured using URI syntax:

```
aws2-ecs:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name for the endpoint, which you can choose freely. The component does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsECSOperation header replaces this option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | ECS2Operations |
| **overrideEndpoint** (producer) | Whether the ECS client sends its requests to the URI of the uriEndpointOverride option instead of the AWS endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the producer takes the request from the message body, as the AWS SDK request class of the operation, for example a ListClustersRequest for listClusters. A body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The AWS region of the ECS client, as the lowercase region ID, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK takes the region from its default region provider chain, such as the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint that the ECS client uses instead of the AWS endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for LocalStack. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **ecsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ecs.EcsClient. When this option is set or autowired, the endpoint does not build a client from the credentials, proxy, region, overrideEndpoint, uriEndpointOverride and trustAllCertificates options, and it does not close the client when it stops. |  | EcsClient |
| **proxyHost** (proxy) | The host name of the proxy through which the ECS client sends its requests. The proxy is used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy through which the ECS client sends its requests. The proxy is used only when proxyHost is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy through which the ECS client sends its requests. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with secretKey. It is required unless ecsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile that useProfileCredentialsProvider loads. If not set, the AWS SDK uses its default profile: the one of the AWS\_PROFILE environment variable, or else default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with accessKey. It is required unless ecsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. It is used only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the ECS client accepts any TLS certificate without validating it, for example the self-signed certificate of a test endpoint set with uriEndpointOverride. It applies to every request of the client, not only to an overridden endpoint. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the ECS client loads its credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, the profile files, and the credentials of the container or the EC2 instance. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the ECS client loads its credentials from a profile of the AWS config and credentials files, the one of profileCredentialsName. It is ignored when useDefaultCredentialsProvider is true. | false | boolean |
| **useSessionCredentials** (security) | Whether the ECS client uses the temporary credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-ecs.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The shared configuration of the component. Each endpoint starts from a copy of it and then applies its own options. |  | ECS2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsECSOperation header replaces this option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | ECS2Operations |
| **overrideEndpoint** (producer) | Whether the ECS client sends its requests to the URI of the uriEndpointOverride option instead of the AWS endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the producer takes the request from the message body, as the AWS SDK request class of the operation, for example a ListClustersRequest for listClusters. A body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The AWS region of the ECS client, as the lowercase region ID, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK takes the region from its default region provider chain, such as the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint that the ECS client uses instead of the AWS endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for LocalStack. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **ecsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ecs.EcsClient. When this option is set or autowired, the endpoint does not build a client from the credentials, proxy, region, overrideEndpoint, uriEndpointOverride and trustAllCertificates options, and it does not close the client when it stops. |  | EcsClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy through which the ECS client sends its requests. The proxy is used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy through which the ECS client sends its requests. The proxy is used only when proxyHost is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy through which the ECS client sends its requests. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with secretKey. It is required unless ecsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile that useProfileCredentialsProvider loads. If not set, the AWS SDK uses its default profile: the one of the AWS\_PROFILE environment variable, or else default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with accessKey. It is required unless ecsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. It is used only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the ECS client accepts any TLS certificate without validating it, for example the self-signed certificate of a test endpoint set with uriEndpointOverride. It applies to every request of the client, not only to an overridden endpoint. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the ECS client loads its credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, the profile files, and the credentials of the container or the EC2 instance. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the ECS client loads its credentials from a profile of the AWS config and credentials files, the one of profileCredentialsName. It is ignored when useDefaultCredentialsProvider is true. | false | boolean |
| **useSessionCredentials** (security) | Whether the ECS client uses the temporary credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Elastic Container Service (ECS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsECSOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | ECS2Operations |
| **CamelAwsECSMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#MAX_RESULTS) | The maximum number of clusters that listClusters returns in one page, from 1 to 100. If not set, Amazon ECS returns up to 100. |  | Integer |
| **CamelAwsECSClusterName** (producer) Constant: [`CLUSTER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#CLUSTER_NAME) | The short name or the full ARN of the cluster. createCluster takes the name of the new cluster and deleteCluster requires it. If not set, Amazon ECS uses the cluster named default for createCluster and describeCluster. |  | String |
| **CamelAwsECSNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#NEXT_TOKEN) | The token of the next page of listClusters. The producer reads it to request that page, and sets it from the response, or to null on the last page. |  | String |
| **CamelAwsECSIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#IS_TRUNCATED) | Whether more clusters follow the ones that listClusters returned, that is whether the response has a next token. The producer sets it. |  | Boolean |
| **CamelAwsECSClusterArn** (producer) Constant: [`CLUSTER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ecs/latest/org/apache/camel/component/aws2/ecs/ECS2Constants.html#CLUSTER_ARN) | The ARN of the cluster that the operation created, described or deleted. The producer sets it. |  | String |

## Message Body

The message body at each side of the AWS Elastic Container Service (ECS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the name of the cluster in CamelAwsECSClusterName. With pojoRequest=true the request of the AWS SDK for the operation, such as a ListClustersRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the ListClustersResponse of listClusters, with the token of the next page in a header. describeCluster of a cluster that does not exist does not fail: the response lists it in its failures. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).