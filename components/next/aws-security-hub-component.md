# AWS Security Hub

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send security findings to AWS Security Hub, and read and change the ones that are there.

-   **Category**: Cloud, Security
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws-security-hub.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-security-hub</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws-security-hub-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws-security-hub` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (23) | [Message Body](#_generated_body)

## Example

This route sends a finding:

_Java-only: a finding is an object of the AWS library_

```java
from("direct:report")
    .setBody(e -> AwsSecurityFinding.builder()
        .schemaVersion("2018-10-08")
        .id("scan-4711")
        .productArn("arn:aws:securityhub:eu-west-1:123456789012"
            + ":product/123456789012/default")
        .generatorId("image-scanner")
        .awsAccountId("123456789012")
        .types("Software and Configuration Checks/Vulnerabilities/CVE")
        .createdAt(Instant.now().toString())
        .updatedAt(Instant.now().toString())
        .severity(s -> s.label(SeverityLabel.HIGH))
        .title("Old library in the image shop")
        .description("The image shop:1.4 has a library with a known problem")
        .resources(r -> r.type("Container").id("shop:1.4"))
        .build())
    .to("aws-security-hub:findings?operation=batchImportFindings");
```

All these fields are required. The word `findings` after the colon in the endpoint is only a label. The `productArn` is the one for your own findings: put in your region and the number of your account.

The body can also be a list with up to 100 findings. When you send one again with the same `id`, AWS changes the one that it has.

**When AWS refuses a finding**, the route fails, and the error says which one and why. The others are stored. The headers `CamelAwsSecurityHubSuccessCount` and `CamelAwsSecurityHubFailedCount` have the numbers.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-security-hub.use-default-credentials-provider = true
camel.component.aws-security-hub.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `securityhub:BatchImportFindings`.

Security Hub must be turned on in the account and the region.

## Read and Change Findings

This route reads the critical findings that nobody has worked on:

_Java-only: the filter is an object of the AWS library_

```java
from("direct:newFindings")
    .setHeader("CamelAwsSecurityHubFilters", constant(
        AwsSecurityFindingFilters.builder()
            .severityLabel(f -> f.comparison("EQUALS").value("CRITICAL"))
            .workflowStatus(f -> f.comparison("EQUALS").value("NEW"))
            .build()))
    .to("aws-security-hub:findings?operation=getFindings")
    .split(simple("${body.findings}"))
        .log("${body.title}")
    .end();
```

And this one marks a finding as done:

_Java-only: the headers are objects of the AWS library_

```java
from("direct:done")
    .process(e -> {
        Message m = e.getMessage();
        m.setHeader("CamelAwsSecurityHubFindingIdentifiers", List.of(
            AwsSecurityFindingIdentifier.builder()
                .id(m.getHeader("findingId", String.class))
                .productArn(m.getHeader("productArn", String.class))
                .build()));
        m.setHeader("CamelAwsSecurityHubWorkflow",
            WorkflowUpdate.builder().status("RESOLVED").build());
        m.setHeader("CamelAwsSecurityHubNote",
            NoteUpdate.builder().text("The image is updated")
                .updatedBy("shop-team").build());
    })
    .to("aws-security-hub:findings?operation=batchUpdateFindings");
```

> **Note**
> These headers need the objects of the AWS library. A JSON text in them fails.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsSecurityHubOperation`. Without it, the operation is `batchImportFindings`. The names of all headers start with `CamelAwsSecurityHub`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `batchImportFindings` | Sends findings, from the body or the header | `Findings` |
| `getFindings` | Reads findings | `Filters`, `MaxResults`, `NextToken` |
| `batchUpdateFindings` | Changes findings | `FindingIdentifiers`, `Workflow`, `Note`, `Severity`, `VerificationState`, `Confidence`, `Criticality`, `Types`, `UserDefinedFields`, `RelatedFindings` |
| `getFindingHistory` | Shows what has changed in a finding | `FindingId`, `ProductArn`, `MaxResults`, `NextToken` |
| `getFindingAggregator` | Shows how findings of several regions come together | `FindingAggregatorArn` |
| `describeHub` | Shows the settings of Security Hub | `HubArn` |
| `listEnabledProductsForImport` | Lists the products that may send findings | `MaxResults`, `NextToken` |

A list comes in pages. When the header `CamelAwsSecurityHubNextToken` is there after a call, call it again to get the next page. Remove this header before you call **another** operation, as the token is only for this one.

With `pojoRequest=true`, the body is a request that you have made with the AWS library, and Camel sends it as it is.

TIP: The newer version of Security Hub uses the [OCSF](https://schema.ocsf.io/) format for its findings. Camel reads it with the [OCSF](dataformats/ocsf-dataformat.md) data format.

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Security Hub endpoint is configured using URI syntax:

```
aws-security-hub:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of your choice for the endpoint. The producer does not send it to Security Hub. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsSecurityHubOperation header replaces this option.

Enum values:

-   batchImportFindings
    
-   getFindings
    
-   batchUpdateFindings
    
-   getFindingHistory
    
-   describeHub
    
-   listEnabledProductsForImport
    
-   getFindingAggregator
    





 | batchImportFindings | SecurityHubOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a GetFindingsRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Security Hub, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **securityHubClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.securityhub.SecurityHubClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | SecurityHubClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Security Hub connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Security Hub connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Security Hub uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Security Hub trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-security-hub.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | SecurityHubConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsSecurityHubOperation header replaces this option.

Enum values:

-   batchImportFindings
    
-   getFindings
    
-   batchUpdateFindings
    
-   getFindingHistory
    
-   describeHub
    
-   listEnabledProductsForImport
    
-   getFindingAggregator
    





 | batchImportFindings | SecurityHubOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a GetFindingsRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Security Hub, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **securityHubClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.securityhub.SecurityHubClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | SecurityHubClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Security Hub connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Security Hub connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Security Hub uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Security Hub trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Security Hub component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsSecurityHubOperation** (all) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   batchImportFindings
    
-   getFindings
    
-   batchUpdateFindings
    
-   getFindingHistory
    
-   describeHub
    
-   listEnabledProductsForImport
    
-   getFindingAggregator
    





 |  | SecurityHubOperations |
| **CamelAwsSecurityHubFindings** (batchImportFindings) Constant: [`FINDINGS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FINDINGS) | The findings that batchImportFindings imports, as a List of AwsSecurityFinding. When not set or empty, the findings are taken from the body: a Collection or an array of AwsSecurityFinding, or one AwsSecurityFinding. Security Hub accepts at most 100 findings in one request. |  | List |
| **CamelAwsSecurityHubFindingIdentifiers** (batchUpdateFindings) Constant: [`FINDING_IDENTIFIERS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FINDING_IDENTIFIERS) | The findings that batchUpdateFindings updates, as a List of AwsSecurityFindingIdentifier, each with the ID of a finding and the ARN of the product that generated it. batchUpdateFindings requires it, and Security Hub accepts at most 100 findings in one request. |  | List |
| **CamelAwsSecurityHubFilters** (getFindings) Constant: [`FILTERS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FILTERS) | The filters that select the findings that getFindings returns. It must be an AwsSecurityFindingFilters object; a value of another type, such as JSON text, fails the exchange. |  | AwsSecurityFindingFilters |
| **CamelAwsSecurityHubNote** (batchUpdateFindings) Constant: [`NOTE`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#NOTE) | The note that batchUpdateFindings sets on the findings, as a NoteUpdate with the text of the note and the name of who updated it. It must be a NoteUpdate object; a value of another type fails the exchange. |  | NoteUpdate |
| **CamelAwsSecurityHubSeverity** (batchUpdateFindings) Constant: [`SEVERITY`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#SEVERITY) | The severity that batchUpdateFindings sets on the findings, as a SeverityUpdate, for example with the label HIGH. It must be a SeverityUpdate object; a value of another type fails the exchange. |  | SeverityUpdate |
| **CamelAwsSecurityHubWorkflow** (batchUpdateFindings) Constant: [`WORKFLOW`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#WORKFLOW) | The workflow status that batchUpdateFindings sets on the findings, as a WorkflowUpdate with the status NEW, NOTIFIED, RESOLVED or SUPPRESSED. It must be a WorkflowUpdate object; a value of another type fails the exchange. |  | WorkflowUpdate |
| **CamelAwsSecurityHubVerificationState** (batchUpdateFindings) Constant: [`VERIFICATION_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#VERIFICATION_STATE) | The verification state that batchUpdateFindings sets on the findings: UNKNOWN, TRUE\_POSITIVE, FALSE\_POSITIVE or BENIGN\_POSITIVE. |  | String |
| **CamelAwsSecurityHubConfidence** (batchUpdateFindings) Constant: [`CONFIDENCE`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#CONFIDENCE) | The confidence that batchUpdateFindings sets on the findings: the likelihood, from 0 to 100, that a finding identifies the behavior or issue that it is meant to identify. |  | Integer |
| **CamelAwsSecurityHubCriticality** (batchUpdateFindings) Constant: [`CRITICALITY`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#CRITICALITY) | The criticality that batchUpdateFindings sets on the findings: the importance, from 0 to 100, of the resources of a finding. |  | Integer |
| **CamelAwsSecurityHubUserDefinedFields** (batchUpdateFindings) Constant: [`USER_DEFINED_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#USER_DEFINED_FIELDS) | The custom name and value pairs that batchUpdateFindings sets on the findings, as a Map of String to String. |  | Map |
| **CamelAwsSecurityHubRelatedFindings** (batchUpdateFindings) Constant: [`RELATED_FINDINGS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#RELATED_FINDINGS) | The findings that batchUpdateFindings relates to the updated findings, as a List of RelatedFinding, each with the ID of a finding and the ARN of the product that generated it. |  | List |
| **CamelAwsSecurityHubTypes** (batchUpdateFindings) Constant: [`TYPES`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#TYPES) | The finding types that batchUpdateFindings sets on the findings, each in the format namespace/category/classifier. |  | List |
| **CamelAwsSecurityHubNextToken** (getFindings listEnabledProductsForImport getFindingHistory) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#NEXT_TOKEN) | The token for the next set of results. It is both an input and an output: the operation sends it and then sets it to the token of the response, so remove it before calling a different list operation in the same route. |  | String |
| **CamelAwsSecurityHubMaxResults** (getFindings listEnabledProductsForImport getFindingHistory) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#MAX_RESULTS) | The maximum number of results in one page of getFindings, getFindingHistory or listEnabledProductsForImport. Security Hub accepts a value of at most 100. |  | Integer |
| **CamelAwsSecurityHubFailedCount** (batchImportFindings) Constant: [`FAILED_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FAILED_COUNT) | The count of findings that failed to import. When it is more than zero, the exchange fails with an exception naming the failed findings. |  | Integer |
| **CamelAwsSecurityHubSuccessCount** (batchImportFindings) Constant: [`SUCCESS_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#SUCCESS_COUNT) | The count of findings that were successfully imported. |  | Integer |
| **CamelAwsSecurityHubUnprocessedFindings** (batchUpdateFindings) Constant: [`UNPROCESSED_FINDINGS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#UNPROCESSED_FINDINGS) | The findings that batchUpdateFindings did not update, each with an error code and an error message. Unlike a finding that batchImportFindings does not import, they do not fail the exchange. |  | List |
| **CamelAwsSecurityHubProcessedFindings** (batchUpdateFindings) Constant: [`PROCESSED_FINDINGS`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#PROCESSED_FINDINGS) | The list of findings that were updated successfully. |  | List |
| **CamelAwsSecurityHubFindingId** (getFindingHistory) Constant: [`FINDING_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FINDING_ID) | The ID of the finding whose history getFindingHistory returns. getFindingHistory requires it, together with the CamelAwsSecurityHubProductArn header. |  | String |
| **CamelAwsSecurityHubProductArn** (getFindingHistory) Constant: [`PRODUCT_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#PRODUCT_ARN) | The ARN of the product that generated the finding whose history getFindingHistory returns. getFindingHistory requires it, together with the CamelAwsSecurityHubFindingId header. |  | String |
| **CamelAwsSecurityHubFindingAggregatorArn** (getFindingAggregator) Constant: [`FINDING_AGGREGATOR_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#FINDING_AGGREGATOR_ARN) | The ARN of the finding aggregator whose configuration getFindingAggregator returns. getFindingAggregator requires it. |  | String |
| **CamelAwsSecurityHubHubArn** (describeHub) Constant: [`HUB_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws-security-hub/latest/org/apache/camel/component/aws/securityhub/SecurityHubConstants.html#HUB_ARN) | The ARN of the hub to describe. When not set, describeHub describes the hub of the account in the region of the client. |  | String |

## Message Body

The message body at each side of the AWS Security Hub component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
batchImportFindings, the default, imports the findings of the CamelAwsSecurityHubFindings header, or else of the body: a Collection or an array of the AwsSecurityFinding of the AWS SDK, or one AwsSecurityFinding. JSON text, a Map, or a Collection or an array of anything else fails. The other operations take their input from headers, such as CamelAwsSecurityHubFilters. With pojoRequest=true the request of the AWS SDK for the operation, such as a GetFindingsRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the BatchImportFindingsResponse of batchImportFindings, with the counts in the CamelAwsSecurityHubSuccessCount and CamelAwsSecurityHubFailedCount headers: a finding that is not imported fails the exchange. getFindings gives a GetFindingsResponse, with the token of the next page in the CamelAwsSecurityHubNextToken header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).