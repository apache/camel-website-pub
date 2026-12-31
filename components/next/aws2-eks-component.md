# AWS Elastic Kubernetes Service (EKS)

The AWS2 EKS component supports create, delete, describe and list clusters [AWS EKS](https://aws.amazon.com/eks/) clusters instances.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon EKS. More information is available at [Amazon EKS](https://aws.amazon.com/eks/).

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-eks.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-eks.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-eks</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-eks-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-eks</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-eks` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
aws2-eks://label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

Required EKS component options

You have to provide the eksClient in the Registry or your accessKey and secretKey to access the [Amazon EKS](https://aws.amazon.com/eks/) service.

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

### EKS Producer operations

Camel-AWS EKS component provides the following operation on the producer side:

-   listClusters
    
-   createCluster
    
-   describeCluster
    
-   deleteCluster
    

## Examples

### Producer Examples

-   listClusters: this operation will list the available clusters in EKS
    

**Java**

```java
from("direct:listClusters")
    .to("aws2-eks://test?eksClient=#amazonEksClient&operation=listClusters");
```

**XML**

```xml
<route>
  <from uri="direct:listClusters"/>
  <to uri="aws2-eks://test?eksClient=#amazonEksClient&amp;operation=listClusters"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listClusters
      steps:
        - to:
            uri: aws2-eks://test
            parameters:
              eksClient: "#amazonEksClient"
              operation: listClusters
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as a body. In AWS EKS there are multiple operations you can submit, as an example for List cluster request, you can do something like:

_Java-only: using a POJO request body with the AWS SDK builder_

```java
from("direct:start")
  .setBody(ListClustersRequest.builder().maxResults(12).build())
  .to("aws2-eks://test?eksClient=#amazonEksClient&operation=listClusters&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Elastic Kubernetes Service (EKS) endpoint is configured using URI syntax:

```
aws2-eks:label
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
**Required** The operation that the producer performs. The CamelAwsEKSOperation header replaces this option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | EKS2Operations |
| **overrideEndpoint** (producer) | Whether the EKS client sends its requests to the URI of the uriEndpointOverride option instead of the AWS endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the producer takes the request from the message body, as the AWS SDK request class of the operation, for example a CreateClusterRequest for createCluster. A body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The AWS region of the EKS client, as the lowercase region ID, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK takes the region from its default region provider chain, such as the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint that the EKS client uses instead of the AWS endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for LocalStack. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether the EKS client loads its credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, a web identity token, the profile files, and the credentials of the container or the EC2 instance. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether the EKS client loads its credentials from a profile of the AWS config and credentials files, the one of profileCredentialsName. It is ignored when useDefaultCredentialsProvider is true. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **eksClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.eks.EksClient. When this option is set or autowired, the endpoint does not build a client from the credentials, proxy, region, overrideEndpoint, uriEndpointOverride and trustAllCertificates options, and it does not close the client when it stops. |  | EksClient |
| **proxyHost** (proxy) | The host name of the proxy through which the EKS client sends its requests. The proxy is used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy through which the EKS client sends its requests. The proxy is used only when proxyHost is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy through which the EKS client sends its requests. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with secretKey. It is required unless eksClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile that useProfileCredentialsProvider loads. If not set, the AWS SDK uses its default profile: the one of the aws.profile system property or the AWS\_PROFILE environment variable, or else default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with accessKey. It is required unless eksClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. It is used only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the EKS client accepts any TLS certificate without validating it, for example the self-signed certificate of a test endpoint set with uriEndpointOverride. It applies to every request of the client, not only to an overridden endpoint. | false | boolean |
| **useSessionCredentials** (security) | Whether the EKS client uses the temporary credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-eks.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The shared configuration of the component. Each endpoint starts from a copy of it and then applies its own options. |  | EKS2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsEKSOperation header replaces this option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | EKS2Operations |
| **overrideEndpoint** (producer) | Whether the EKS client sends its requests to the URI of the uriEndpointOverride option instead of the AWS endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the producer takes the request from the message body, as the AWS SDK request class of the operation, for example a CreateClusterRequest for createCluster. A body of another type fails. If false, the producer builds the request from the headers. | false | boolean |
| **region** (producer) | 

The AWS region of the EKS client, as the lowercase region ID, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK takes the region from its default region provider chain, such as the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint that the EKS client uses instead of the AWS endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for LocalStack. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether the EKS client loads its credentials with the default credentials provider chain of the AWS SDK: system properties, environment variables, a web identity token, the profile files, and the credentials of the container or the EC2 instance. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether the EKS client loads its credentials from a profile of the AWS config and credentials files, the one of profileCredentialsName. It is ignored when useDefaultCredentialsProvider is true. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **eksClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.eks.EksClient. When this option is set or autowired, the endpoint does not build a client from the credentials, proxy, region, overrideEndpoint, uriEndpointOverride and trustAllCertificates options, and it does not close the client when it stops. |  | EksClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy through which the EKS client sends its requests. The proxy is used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy through which the EKS client sends its requests. The proxy is used only when proxyHost is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy through which the EKS client sends its requests. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with secretKey. It is required unless eksClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile that useProfileCredentialsProvider loads. If not set, the AWS SDK uses its default profile: the one of the aws.profile system property or the AWS\_PROFILE environment variable, or else default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with accessKey. It is required unless eksClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. It is used only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the EKS client accepts any TLS certificate without validating it, for example the self-signed certificate of a test endpoint set with uriEndpointOverride. It applies to every request of the client, not only to an overridden endpoint. | false | boolean |
| **useSessionCredentials** (security) | Whether the EKS client uses the temporary credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. It is ignored when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Elastic Kubernetes Service (EKS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsEKSOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listClusters
    
-   describeCluster
    
-   createCluster
    
-   deleteCluster
    





 |  | EKS2Operations |
| **CamelAwsEKSMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#MAX_RESULTS) | The maximum number of clusters that listClusters returns in one page, from 1 to 100. If not set, Amazon EKS returns up to 100. |  | Integer |
| **CamelAwsEKSClusterName** (producer) Constant: [`CLUSTER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#CLUSTER_NAME) | The name of the cluster. describeCluster and deleteCluster require it, and createCluster takes it as the name of the new cluster, which must be unique in the region and the AWS account. |  | String |
| **CamelAwsEKSRoleARN** (producer) Constant: [`ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#ROLE_ARN) | The ARN of the IAM role that gives the Kubernetes control plane of the new cluster permission to call AWS API operations on your behalf (the cluster service role). Only createCluster uses it. |  | String |
| **CamelAwsEKSVPCConfig** (producer) Constant: [`VPC_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#VPC_CONFIG) | The VPC configuration of the control plane of the new cluster, such as its subnets (at least two) and security groups. Only createCluster uses it. A value of another type than VpcConfigRequest fails. |  | VpcConfigRequest |
| **CamelAwsEKSNextToken** (listClusters) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#NEXT_TOKEN) | The token of the next page of listClusters. The producer reads it to request that page, and sets it from the response, or to null on the last page. |  | String |
| **CamelAwsEKSIsTruncated** (listClusters) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#IS_TRUNCATED) | Whether more clusters follow the ones that listClusters returned, that is whether the response has a next token. The producer sets it. |  | Boolean |
| **CamelAwsEKSClusterArn** (createCluster describeCluster deleteCluster) Constant: [`CLUSTER_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eks/latest/org/apache/camel/component/aws2/eks/EKS2Constants.html#CLUSTER_ARN) | The ARN of the cluster that the operation created, described or deleted. The producer sets it. |  | String |

## Message Body

The message body at each side of the AWS Elastic Kubernetes Service (EKS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the name of the cluster in CamelAwsEKSClusterName. With pojoRequest=true the request of the AWS SDK for the operation, such as a ListClustersRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the ListClustersResponse of listClusters, with the token of the next page in a header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).