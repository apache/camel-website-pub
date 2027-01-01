# AWS Managed Streaming for Apache Kafka (MSK)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, look at and delete the clusters of Amazon MSK. They are Apache Kafka clusters that AWS runs for you.

> **Note**
> This component does not send or receive messages. For this, use the [Kafka component](kafka-component.md) with the address of your cluster.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-msk.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-msk.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-msk</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-msk-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-msk</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-msk` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

This route shows if a cluster is ready:

**Java**

```java
from("direct:state")
    .setHeader("CamelAwsMSKClusterArn",
        constant("arn:aws:kafka:eu-west-1:123456789012:cluster/shop/1a2b3c4d-1"))
    .to("aws2-msk:shop?operation=describeCluster")
    .log("The cluster is ${header.CamelAwsMSKClusterState}");
```

**XML**

```xml
<route>
  <from uri="direct:state"/>
  <setHeader name="CamelAwsMSKClusterArn">
    <constant>arn:aws:kafka:eu-west-1:123456789012:cluster/shop/1a2b3c4d-1</constant>
  </setHeader>
  <to uri="aws2-msk:shop?operation=describeCluster"/>
  <log message="The cluster is ${header.CamelAwsMSKClusterState}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:state
      steps:
        - setHeader:
            name: CamelAwsMSKClusterArn
            expression:
              constant:
                expression: "arn:aws:kafka:eu-west-1:123456789012:cluster/shop/1a2b3c4d-1"
        - to:
            uri: aws2-msk:shop
            parameters:
              operation: describeCluster
        - log:
            message: "The cluster is ${header.CamelAwsMSKClusterState}"
```

It is `ACTIVE` when the cluster is ready. Each operation needs the ARN of the cluster, and not its name. `listClusters` shows both. The word `shop` after the colon is only a label.

## Create a Cluster

_Java-only: the networks are an object of the AWS library_

```java
from("direct:newCluster")
    .setHeader("CamelAwsMSKClusterName", constant("shop"))
    .setHeader("CamelAwsMSKClusterKafkaVersion", constant("3.9.x"))
    .setHeader("CamelAwsMSKBrokerNodesNumber", constant(2))
    .setHeader("CamelAwsMSKBrokerNodesGroupInfo",
        constant(BrokerNodeGroupInfo.builder()
            .instanceType("kafka.m7g.large")
            .clientSubnets("subnet-0a1b", "subnet-0c2d")
            .build()))
    .to("aws2-msk:shop?operation=createCluster")
    .log("New cluster ${header.CamelAwsMSKClusterArn}");
```

The number of brokers must be a multiple of the number of networks. It takes a while until the cluster is ready, and it costs money from then on.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-msk.use-default-credentials-provider = true
camel.component.aws2-msk.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `kafka:DescribeCluster`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsMSKOperation`. The names of all headers start with `CamelAwsMSK`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `listClusters` | Lists the clusters. The filter is the start of the name | `ClusterFilter`, `MaxResults`, `NextToken` |
| `describeCluster` | Shows a cluster | `ClusterArn` |
| `createCluster` | Creates a cluster | `ClusterName`, `ClusterKafkaVersion`, `BrokerNodesNumber`, `BrokerNodesGroupInfo` |
| `deleteCluster` | Deletes a cluster with all its messages | `ClusterArn` |

A list comes in pages. When the header `CamelAwsMSKIsTruncated` is `true`, there is a next page, and `CamelAwsMSKNextToken` has its token. Call the same operation again to get it. Set the size of a page with `CamelAwsMSKMaxResults`.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:newSecureCluster")
    .setBody(constant(CreateClusterRequest.builder()
        .clusterName("shop")
        .kafkaVersion("3.9.x")
        .numberOfBrokerNodes(2)
        .brokerNodeGroupInfo(b -> b
            .instanceType("kafka.m7g.large")
            .clientSubnets("subnet-0a1b", "subnet-0c2d"))
        .clientAuthentication(a -> a.sasl(s -> s.iam(i -> i.enabled(true))))
        .build()))
    .to("aws2-msk:shop?operation=createCluster&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Managed Streaming for Apache Kafka (MSK) endpoint is configured using URI syntax:

```
aws2-msk:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to Amazon MSK. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsMSKOperation header replaces this option.

Enum values:

-   listClusters
    
-   createCluster
    
-   deleteCluster
    
-   describeCluster
    





 |  | MSK2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a ListClustersRequest for listClusters or a CreateClusterRequest for createCluster, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon MSK, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **mskClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kafka.KafkaClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | KafkaClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon MSK connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon MSK connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon MSK uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless mskClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless mskClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon MSK trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-msk.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | MSK2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsMSKOperation header replaces this option.

Enum values:

-   listClusters
    
-   createCluster
    
-   deleteCluster
    
-   describeCluster
    





 |  | MSK2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a ListClustersRequest for listClusters or a CreateClusterRequest for createCluster, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon MSK, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **mskClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kafka.KafkaClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | KafkaClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon MSK connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon MSK connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon MSK uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless mskClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless mskClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon MSK trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Managed Streaming for Apache Kafka (MSK) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsMSKOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listClusters
    
-   createCluster
    
-   deleteCluster
    
-   describeCluster
    





 |  | MSK2Operations |
| **CamelAwsMSKClusterFilter** (producer) Constant: [`CLUSTERS_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#CLUSTERS_FILTER) | A prefix of the cluster names for listClusters: Amazon MSK lists only the clusters whose names start with it. When not set, listClusters lists all clusters. |  | String |
| **CamelAwsMSKClusterName** (producer) Constant: [`CLUSTER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#CLUSTER_NAME) | The name of the cluster that createCluster creates, which createCluster requires. Amazon MSK accepts a name of 1 to 64 characters. |  | String |
| **CamelAwsMSKClusterArn** (producer) Constant: [`CLUSTER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#CLUSTER_ARN) | The Amazon Resource Name (ARN) of the cluster that deleteCluster and describeCluster act on, which they require. createCluster and describeCluster set it to the ARN of the cluster. |  | String |
| **CamelAwsMSKClusterKafkaVersion** (producer) Constant: [`CLUSTER_KAFKA_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#CLUSTER_KAFKA_VERSION) | The version of Apache Kafka of the cluster that createCluster creates, such as 3.6.0, which must be a version that Amazon MSK supports. createCluster requires it. |  | String |
| **CamelAwsMSKBrokerNodesNumber** (producer) Constant: [`BROKER_NODES_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#BROKER_NODES_NUMBER) | The number of broker nodes of the cluster that createCluster creates, which createCluster requires. Amazon MSK requires a multiple of the number of client subnets of the CamelAwsMSKBrokerNodesGroupInfo header, as it spreads the brokers evenly over them. |  | Integer |
| **CamelAwsMSKBrokerNodesGroupInfo** (producer) Constant: [`BROKER_NODES_GROUP_INFO`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#BROKER_NODES_GROUP_INFO) | The setup of the broker nodes of the cluster that createCluster creates, as a BrokerNodeGroupInfo of the AWS SDK with the instance type, the client subnets and optionally the security groups and the storage. createCluster requires it. |  | BrokerNodeGroupInfo |
| **CamelAwsMSKNextToken** (listClusters) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#NEXT_TOKEN) | The token of a page of listClusters. listClusters reads it to return that page instead of the first one, and sets it to the token of the next page, which has no value on the last page. |  | String |
| **CamelAwsMSKMaxResults** (listClusters) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#MAX_RESULTS) | The maximum number of clusters in one page of listClusters. When not set, Amazon MSK returns up to 100 clusters per page. |  | Integer |
| **CamelAwsMSKIsTruncated** (listClusters) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#IS_TRUNCATED) | Whether listClusters has more clusters after the returned page, that is whether the CamelAwsMSKNextToken header has a value. |  | Boolean |
| **CamelAwsMSKClusterState** (createCluster describeCluster) Constant: [`CLUSTER_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-msk/latest/org/apache/camel/component/aws2/msk/MSK2Constants.html#CLUSTER_STATE) | The state of the cluster that createCluster created or describeCluster described, such as CREATING, ACTIVE, UPDATING, DELETING or FAILED. |  | String |

## Message Body

The message body at each side of the AWS Managed Streaming for Apache Kafka (MSK) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the ARN of the cluster in CamelAwsMSKClusterArn. With pojoRequest=true the request of the AWS SDK for the operation, such as a ListClustersRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the ListClustersResponse of listClusters, with the token of the next page in a header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).