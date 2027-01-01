# AWS Config Service

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Set up the rules of AWS Config from a route, and ask if your resources follow them.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws-config.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws config` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-config</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws-config-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws-config` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Example

This route adds a rule of AWS, which checks that all your S3 buckets keep old versions:

**Java**

```java
from("direct:addRule")
    .setHeader("CamelAwsConfigRuleName", constant("buckets-with-versions"))
    .setHeader("CamelAwsConfigRuleSource", constant("AWS"))
    .setHeader("CamelAwsConfigRuleSourceIdentifier", constant("S3_BUCKET_VERSIONING_ENABLED"))
    .to("aws-config:rules?operation=putConfigRule");
```

**XML**

```xml
<route>
  <from uri="direct:addRule"/>
  <setHeader name="CamelAwsConfigRuleName">
    <constant>buckets-with-versions</constant>
  </setHeader>
  <setHeader name="CamelAwsConfigRuleSource">
    <constant>AWS</constant>
  </setHeader>
  <setHeader name="CamelAwsConfigRuleSourceIdentifier">
    <constant>S3_BUCKET_VERSIONING_ENABLED</constant>
  </setHeader>
  <to uri="aws-config:rules?operation=putConfigRule"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:addRule
      steps:
        - setHeader:
            name: CamelAwsConfigRuleName
            expression:
              constant:
                expression: buckets-with-versions
        - setHeader:
            name: CamelAwsConfigRuleSource
            expression:
              constant:
                expression: AWS
        - setHeader:
            name: CamelAwsConfigRuleSourceIdentifier
            expression:
              constant:
                expression: S3_BUCKET_VERSIONING_ENABLED
        - to:
            uri: aws-config:rules
            parameters:
              operation: putConfigRule
```

The name is your choice. AWS has a [list of its rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html). The word `rules` after the colon is only a label.

And this one asks every morning if the rule is followed:

**Java**

```java
from("quartz:check?cron=0+0+7+*+*+?")
    .setHeader("CamelAwsConfigRuleName", constant("buckets-with-versions"))
    .to("aws-config:rules?operation=describeRuleCompliance")
    .log("${body.complianceByConfigRules}");
```

**XML**

```xml
<route>
  <from uri="quartz:check?cron=0+0+7+*+*+?"/>
  <setHeader name="CamelAwsConfigRuleName">
    <constant>buckets-with-versions</constant>
  </setHeader>
  <to uri="aws-config:rules?operation=describeRuleCompliance"/>
  <log message="${body.complianceByConfigRules}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:check
      parameters:
        cron: "0+0+7+*+*+?"
      steps:
        - setHeader:
            name: CamelAwsConfigRuleName
            expression:
              constant:
                expression: buckets-with-versions
        - to:
            uri: aws-config:rules
            parameters:
              operation: describeRuleCompliance
        - log:
            message: "${body.complianceByConfigRules}"
```

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-config.use-default-credentials-provider = true
camel.component.aws-config.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `config:PutConfigRule` and `config:DescribeComplianceByConfigRule`.

AWS Config must be turned on in the account and the region.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsConfigOperation`. The answer of AWS is the new body.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `putConfigRule` | Creates a rule, or changes it | `CamelAwsConfigRuleName`, `CamelAwsConfigRuleSource`, `CamelAwsConfigRuleSourceIdentifier` |
| `removeConfigRule` | Deletes a rule | `CamelAwsConfigRuleName` |
| `describeRuleCompliance` | Says if the rule is followed, or all rules without the header | `CamelAwsConfigRuleName` |
| `putConformancePack` | Creates a conformance pack, which is a set of rules in a YAML template, or changes it | `CamelAwsConformancePackName`, and the template in `CamelAwsConfigConformacePackTemplateBody`, or its place in S3 in `CamelAwsConfigConformacePackS3TemplateURI` |
| `removeConformancePack` | Deletes a conformance pack | `CamelAwsConformancePackName` |
> **Note**
> The two headers for the template are really written `Conformace`, without the second `n`.

For a rule of your own, set `CamelAwsConfigRuleSource` to `CUSTOM_LAMBDA`, and `CamelAwsConfigRuleSourceIdentifier` to the ARN of the Lambda function. For settings without a header, such as the parameters of a rule, make the request with the AWS library, and set `pojoRequest=true`.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws config --background
```

Tell Camel to use it:

```properties
camel.component.aws-config.access-key = accesskey
camel.component.aws-config.secret-key = secretkey
camel.component.aws-config.region = us-east-1
camel.component.aws-config.override-endpoint = true
camel.component.aws-config.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Config Service endpoint is configured using URI syntax:

```
aws-config:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to AWS Config. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs on AWS Config: create, update or delete a config rule or a conformance pack, or describe the compliance of config rules. The CamelAwsConfigOperation header replaces this option.

Enum values:

-   putConfigRule
    
-   removeConfigRule
    
-   describeRuleCompliance
    
-   putConformancePack
    
-   removeConformancePack
    





 |  | AWSConfigOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a PutConfigRuleRequest for putConfigRule or a DescribeComplianceByConfigRuleRequest for describeRuleCompliance, which the producer sends as it is. Use it for the request fields that no header sets, such as the scope or input parameters of a rule. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of AWS Config, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **configClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.config.ConfigClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | ConfigClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of AWS Config connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of AWS Config connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of AWS Config uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of AWS Config trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-config.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | AWSConfigConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs on AWS Config: create, update or delete a config rule or a conformance pack, or describe the compliance of config rules. The CamelAwsConfigOperation header replaces this option.

Enum values:

-   putConfigRule
    
-   removeConfigRule
    
-   describeRuleCompliance
    
-   putConformancePack
    
-   removeConformancePack
    





 |  | AWSConfigOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a PutConfigRuleRequest for putConfigRule or a DescribeComplianceByConfigRuleRequest for describeRuleCompliance, which the producer sends as it is. Use it for the request fields that no header sets, such as the scope or input parameters of a rule. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of AWS Config, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **configClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.config.ConfigClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | ConfigClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of AWS Config connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of AWS Config connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of AWS Config uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of AWS Config trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Config Service component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsConfigOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   putConfigRule
    
-   removeConfigRule
    
-   describeRuleCompliance
    
-   putConformancePack
    
-   removeConformancePack
    





 |  | AWSConfigOperations |
| **CamelAwsConfigRuleSourceIdentifier** (producer) Constant: [`RULE_SOURCE_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#RULE_SOURCE_IDENTIFIER) | The source identifier of the config rule that putConfigRule creates or updates. For an AWS managed rule it is the identifier of the managed rule, such as S3\_BUCKET\_VERSIONING\_ENABLED; for a CUSTOM\_LAMBDA rule it is the ARN of the Lambda function that evaluates the rule. AWS Config ignores it for a CUSTOM\_POLICY rule. |  | String |
| **CamelAwsConfigRuleSource** (producer) Constant: [`SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#SOURCE) | The owner of the source of the config rule that putConfigRule creates or updates: AWS for an AWS managed rule, CUSTOM\_LAMBDA for a rule that a Lambda function evaluates, or CUSTOM\_POLICY for a rule with a Guard policy. putConfigRule requires it. The headers do not set the policy details that a CUSTOM\_POLICY rule needs: use pojoRequest for such a rule. |  | String |
| **CamelAwsConfigRuleName** (producer) Constant: [`RULE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#RULE_NAME) | The name of the config rule. putConfigRule creates or updates the rule of this name; removeConfigRule deletes it and requires this header; describeRuleCompliance describes the compliance of this rule only, and of all the rules when the header is not set. |  | String |
| **CamelAwsConformancePackName** (producer) Constant: [`CONFORMACE_PACK_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#CONFORMACE_PACK_NAME) | The name of the conformance pack that putConformancePack creates or updates, or that removeConformancePack deletes. Both operations require it. |  | String |
| **CamelAwsConfigConformacePackS3TemplateURI** (producer) Constant: [`CONFORMACE_PACK_S3_TEMPLATE_URI`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#CONFORMACE_PACK_S3_TEMPLATE_URI) | The S3 URI of the conformance pack template that putConformancePack deploys, such as s3://bucket/prefix/template.yaml. The bucket must be in the same region as the conformance pack. putConformancePack requires this header or the CamelAwsConfigConformacePackTemplateBody header: set only one of them. |  | String |
| **CamelAwsConfigConformacePackTemplateBody** (producer) Constant: [`CONFORMACE_PACK_TEMPLATE_BODY`](https://javadoc.io/doc/org.apache.camel/camel-aws-config/latest/org/apache/camel/component/aws/config/AWSConfigConstants.html#CONFORMACE_PACK_TEMPLATE_BODY) | The full body of the conformance pack template that putConformancePack deploys, as YAML text. putConformancePack requires this header or the CamelAwsConfigConformacePackS3TemplateURI header: set only one of them. |  | String |

## Message Body

The message body at each side of the AWS Config Service component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the rule of putConfigRule in CamelAwsConfigRuleName, CamelAwsConfigRuleSource and CamelAwsConfigRuleSourceIdentifier, and the template of putConformancePack in CamelAwsConfigConformacePackTemplateBody. With pojoRequest=true the request of the AWS SDK for the operation, such as a PutConfigRuleRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the DescribeComplianceByConfigRuleResponse of describeRuleCompliance, or the PutConformancePackResponse with the ARN of the pack. putConfigRule, removeConfigRule and removeConformancePack give an empty response. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).