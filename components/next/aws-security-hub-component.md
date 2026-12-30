# AWS Security Hub

**Since Camel 4.18**

**Only producer is supported**

The AWS Security Hub component allows you to interact with [AWS Security Hub](https://aws.amazon.com/security-hub/) to manage security findings.

AWS Security Hub provides a comprehensive view of your security state in AWS and helps you check your environment against security industry standards and best practices.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon Security Hub. More information is available at [Amazon Security Hub](https://aws.amazon.com/security-hub/).

## URI Format

aws-security-hub://label\[?options\]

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

The AWS Security Hub component supports the following options which are listed below.

   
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

## Endpoint Options

The AWS Security Hub endpoint is configured using URI syntax:

aws-security-hub:label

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

### AWS Security Hub Producer operations

Camel-AWS Security Hub component provides the following operation on the producer side:

-   batchImportFindings
    
-   getFindings
    
-   batchUpdateFindings
    
-   getFindingHistory
    
-   describeHub
    
-   listEnabledProductsForImport
    
-   getFindingAggregator
    

The SDK model headers (`CamelAwsSecurityHubFilters`, `CamelAwsSecurityHubNote`, `CamelAwsSecurityHubSeverity` and `CamelAwsSecurityHubWorkflow`) must hold the AWS SDK object of the type the header lists, such as `AwsSecurityFindingFilters`. A value of another type, such as JSON text, fails the exchange with an `IllegalArgumentException`, as there is no type converter for these classes. To send a request built elsewhere, set `pojoRequest=true` and put the request object, such as `GetFindingsRequest`, in the body.

The `CamelAwsSecurityHubNextToken` header is both an input and an output of `getFindings`, `getFindingHistory` and `listEnabledProductsForImport`: the operation sends the token in the header, and then sets the header to the token of the next page. A route that calls a different list operation afterwards must remove the header first, for example with `removeHeader("CamelAwsSecurityHubNextToken")`, or that operation sends a token it does not know.

#### BatchImportFindings

Import security findings into Security Hub. This is the primary way to send findings from custom integrations.

The findings are taken from the `CamelAwsSecurityHubFindings` header, or else from the body, which can be a `Collection` or an array of `AwsSecurityFinding`, or one `AwsSecurityFinding`. An element of another type fails the exchange with an `IllegalArgumentException`.

When Security Hub does not import some of the findings, the exchange fails with an `IllegalStateException` whose message names the failed finding ids with their error codes and messages. The `CamelAwsSecurityHubFailedCount` and `CamelAwsSecurityHubSuccessCount` headers, and the response in the body, are set before the exchange fails.

_Java-only: uses inline Processor with AWS SDK builder API_

```java
from("direct:importFindings")
    .process(exchange -> {
        AwsSecurityFinding finding = AwsSecurityFinding.builder()
            .schemaVersion("2018-10-08")
            .id("my-finding-id")
            .productArn("arn:aws:securityhub:us-east-1:123456789012:product/123456789012/default")
            .generatorId("my-generator")
            .awsAccountId("123456789012")
            .types("Software and Configuration Checks/Vulnerabilities/CVE")
            .createdAt("2024-01-15T00:00:00.000Z")
            .updatedAt("2024-01-15T00:00:00.000Z")
            .severity(Severity.builder().label(SeverityLabel.HIGH).build())
            .title("Critical vulnerability found")
            .description("A critical vulnerability was detected")
            .resources(Resource.builder()
                .type("AwsEc2Instance")
                .id("arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0")
                .build())
            .build();
        exchange.getIn().setBody(List.of(finding));
    })
    .to("aws-security-hub://findings?operation=batchImportFindings")
    .to("mock:result");
```

#### GetFindings

Retrieve security findings from Security Hub with optional filtering.

_Java-only: uses inline Processor with AWS SDK builder API_

```java
from("direct:getFindings")
    .process(exchange -> {
        AwsSecurityFindingFilters filters = AwsSecurityFindingFilters.builder()
            .severityLabel(StringFilter.builder()
                .comparison(StringFilterComparison.EQUALS)
                .value("CRITICAL")
                .build())
            .build();
        exchange.getIn().setHeader(SecurityHubConstants.FILTERS, filters);
        exchange.getIn().setHeader(SecurityHubConstants.MAX_RESULTS, 10);
    })
    .to("aws-security-hub://findings?operation=getFindings")
    .to("mock:result");
```

#### BatchUpdateFindings

Update security findings with notes, severity changes, workflow status, etc.

_Java-only: uses inline Processor with AWS SDK builder API and Java constants_

```java
from("direct:updateFindings")
    .process(exchange -> {
        List<AwsSecurityFindingIdentifier> identifiers = List.of(
            AwsSecurityFindingIdentifier.builder()
                .id("my-finding-id")
                .productArn("arn:aws:securityhub:us-east-1:123456789012:product/123456789012/default")
                .build()
        );
        exchange.getIn().setHeader(SecurityHubConstants.FINDING_IDENTIFIERS, identifiers);

        NoteUpdate note = NoteUpdate.builder()
            .text("Reviewed and confirmed as false positive")
            .updatedBy("security-team")
            .build();
        exchange.getIn().setHeader(SecurityHubConstants.NOTE, note);

        WorkflowUpdate workflow = WorkflowUpdate.builder()
            .status(WorkflowStatus.RESOLVED)
            .build();
        exchange.getIn().setHeader(SecurityHubConstants.WORKFLOW, workflow);
    })
    .to("aws-security-hub://findings?operation=batchUpdateFindings")
    .to("mock:result");
```

#### DescribeHub

Get information about the Security Hub configuration in your account.

By default the producer describes the hub of the account in the region of the client. To describe the hub of a given ARN, set the `CamelAwsSecurityHubHubArn` header.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:describeHub")
    .to("aws-security-hub://hub?operation=describeHub")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:describeHub"/>
  <to uri="aws-security-hub://hub?operation=describeHub"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:describeHub
      steps:
        - to:
            uri: aws-security-hub://hub
            parameters:
              operation: describeHub
        - to:
            uri: mock:result
```

### OCSF Integration

AWS Security Hub uses the [Open Cybersecurity Schema Framework (OCSF)](https://schema.ocsf.io/) for findings. You can use the Camel OCSF DataFormat to work with security events in a vendor-neutral format, then convert them for import into Security Hub.

_Java-only: uses inline Processor with class literal and method reference_

```java
from("direct:ocsfToSecurityHub")
    .unmarshal().ocsf(DetectionFinding.class)
    .process(exchange -> {
        DetectionFinding ocsf = exchange.getIn().getBody(DetectionFinding.class);
        // Convert OCSF finding to AWS Security Finding format
        AwsSecurityFinding finding = convertToAwsFinding(ocsf);
        exchange.getIn().setBody(List.of(finding));
    })
    .to("aws-security-hub://findings?operation=batchImportFindings");
```

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-security-hub</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.