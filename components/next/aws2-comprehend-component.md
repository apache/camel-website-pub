# AWS Comprehend

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Find out what is in a text with Amazon Comprehend: its language, if it is friendly or angry, which names and places are in it, and if it has personal data.

-   **Category**: Cloud, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-comprehend.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-comprehend</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-comprehend-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-comprehend` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (21) | [Component Options](#_generated_component) (24) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Example

This route looks at the feedback of customers, and sends the negative ones to somebody:

**Java**

```java
from("direct:feedback")
    .to("aws2-comprehend:shop?operation=detectSentiment&languageCode=en")
    .choice()
        .when(header("CamelAwsComprehendDetectedSentiment").isEqualTo("NEGATIVE"))
            .to("direct:callCustomer")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:feedback"/>
  <to uri="aws2-comprehend:shop?operation=detectSentiment&amp;languageCode=en"/>
  <choice>
    <when>
      <simple>${header.CamelAwsComprehendDetectedSentiment} == 'NEGATIVE'</simple>
      <to uri="direct:callCustomer"/>
    </when>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:feedback
      steps:
        - to:
            uri: aws2-comprehend:shop
            parameters:
              operation: detectSentiment
              languageCode: en
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelAwsComprehendDetectedSentiment} == 'NEGATIVE'"
                steps:
                  - to:
                      uri: direct:callCustomer
```

AWS answers with `POSITIVE`, `NEGATIVE`, `NEUTRAL` or `MIXED`, in the header `CamelAwsComprehendDetectedSentiment`. The word `shop` after the colon is only a label.

> **Caution**
> The body is the answer of AWS after each operation, and no longer your text. Keep the text in a [variable](../../manual/variables.md) when you need it later. Or set the option `variableReceive` on the [To](eips/to-eip.md), so that the answer goes into a variable, and your text stays in the body.

## The Language of the Text

Most operations need to know the language. Set `languageCode`, such as `en`. When you do not know it, ask first. This route puts the answer into a variable, so that the text stays in the body:

**Java**

```java
from("direct:anyLanguage")
    .toV("aws2-comprehend:shop?operation=detectDominantLanguage", null, "found")
    .setHeader("CamelAwsComprehendLanguageCode",
        simple("${variable.header:found.CamelAwsComprehendDetectedLanguage}"))
    .to("aws2-comprehend:shop?operation=detectEntities")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:anyLanguage"/>
  <to uri="aws2-comprehend:shop?operation=detectDominantLanguage" variableReceive="found"/>
  <setHeader name="CamelAwsComprehendLanguageCode">
    <simple>${variable.header:found.CamelAwsComprehendDetectedLanguage}</simple>
  </setHeader>
  <to uri="aws2-comprehend:shop?operation=detectEntities"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:anyLanguage
      steps:
        - to:
            uri: aws2-comprehend:shop
            variableReceive: found
            parameters:
              operation: detectDominantLanguage
        - setHeader:
            name: CamelAwsComprehendLanguageCode
            expression:
              simple:
                expression: "${variable.header:found.CamelAwsComprehendDetectedLanguage}"
        - to:
            uri: aws2-comprehend:shop
            parameters:
              operation: detectEntities
        - log:
            message: "${body}"
```

AWS answers with a list of languages. Camel puts the first one into the header `CamelAwsComprehendDetectedLanguage`, and how sure it is into `CamelAwsComprehendDetectedLanguageScore`, from 0 to 1. With `variableReceive`, they are in the variable and not in the message, so the route reads them from there.

Comprehend knows more languages than it can work with. See the [list](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html) of AWS.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-comprehend.use-default-credentials-provider = true
camel.component.aws2-comprehend.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `comprehend:DetectSentiment`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsComprehendOperation`. Without it, the operation is `detectDominantLanguage`. The body is the text, and becomes the answer:

  
| Operation | What it finds | The body afterwards |
| --- | --- | --- |
| `detectDominantLanguage` | The language | A list. The best one is also in the headers |
| `detectSentiment` | If the text is friendly or angry | The answer of AWS, with the scores |
| `detectEntities` | Names of persons and places, organisations, dates and numbers | A list, each with `text`, `type` and `score` |
| `detectKeyPhrases` | The main phrases | A list, each with `text` and `score` |
| `detectSyntax` | Nouns, verbs and so on | A list, one for each word |
| `detectPiiEntities` | Where personal data is, such as mail addresses and card numbers | A list, each with `type`, and the place as `beginOffset` and `endOffset` |
| `containsPiiEntities` | Which kinds of personal data are in the text | A list, each with `name` and `score` |
| `detectToxicContent` | Insults, threats and hate speech | A list, with `toxicity` from 0 to 1, and a score for each kind |
| `classifyDocument` | The class of the text, with your own model | The answer of AWS, with `classes` |

For `classifyDocument`, set the ARN of the endpoint of your model with the option `endpointArn`, or the header `CamelAwsComprehendEndpointArn`. An endpoint costs money for as long as it runs. This operation and `detectDominantLanguage` need no `languageCode`.

### Hide Personal Data

`detectPiiEntities` gives you only the place of the data, and not the data itself. This route uses it to hide the data. It starts with the last place, so that the other ones stay right:

_Java-only: the loop over the places needs code_

```java
from("direct:hidePersonalData")
    .setVariable("text", body())
    .to("aws2-comprehend:shop?operation=detectPiiEntities&languageCode=en")
    .process(e -> {
        var text = new StringBuilder(e.getVariable("text", String.class));
        List<PiiEntity> places = e.getMessage().getBody(List.class);
        places.stream()
            .sorted(Comparator.comparing(PiiEntity::beginOffset).reversed())
            .forEach(p -> text.replace(p.beginOffset(), p.endOffset(),
                "[" + p.typeAsString() + "]"));
        e.getMessage().setBody(text.toString());
    })
    .log("${body}");
```

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:classify")
    .process(e -> e.getMessage().setBody(ClassifyDocumentRequest.builder()
        .endpointArn("arn:aws:comprehend:eu-west-1:123456789012"
            + ":document-classifier-endpoint/mails")
        .text(e.getMessage().getBody(String.class))
        .build()))
    .to("aws2-comprehend:shop?operation=classifyDocument&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Comprehend endpoint is configured using URI syntax:

```
aws2-comprehend:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the operation and its input are given by the options, the headers and the body. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpointArn** (producer) | The ARN of the Amazon Comprehend endpoint that classifies the text, for example the endpoint of a custom document classifier. It is required for classifyDocument and not used by the other operations. The CamelAwsComprehendEndpointArn header replaces this option. It is not used when pojoRequest is true. |  | String |
| **languageCode** (producer) | The language of the text, as a language code of Amazon Comprehend: en, es, fr, de, it, pt, ar, hi, ja, ko, zh or zh-TW. Some operations support fewer of them, such as detectSyntax and detectToxicContent. It is required for every operation except detectDominantLanguage and classifyDocument, which do not use it. The CamelAwsComprehendLanguageCode header replaces this option. It is not used when pojoRequest is true. |  | String |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsComprehendOperation header replaces this option.

Enum values:

-   detectDominantLanguage
    
-   detectEntities
    
-   detectKeyPhrases
    
-   detectSentiment
    
-   detectSyntax
    
-   detectPiiEntities
    
-   detectToxicContent
    
-   classifyDocument
    
-   containsPiiEntities
    





 | detectDominantLanguage | Comprehend2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DetectSentimentRequest for detectSentiment. If true, the producer sends that request as it is, without the languageCode and endpointArn options or their headers, and a body of another type fails. If false, the producer builds the request from the text of the body, the options and the headers. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon Comprehend, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. Amazon Comprehend is not available in every region.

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
| **comprehendClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.comprehend.ComprehendClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | ComprehendClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon Comprehend connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon Comprehend connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon Comprehend uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless comprehendClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless comprehendClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon Comprehend trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-comprehend.`

All 24 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Comprehend2Configuration |
| **endpointArn** (producer) | The ARN of the Amazon Comprehend endpoint that classifies the text, for example the endpoint of a custom document classifier. It is required for classifyDocument and not used by the other operations. The CamelAwsComprehendEndpointArn header replaces this option. It is not used when pojoRequest is true. |  | String |
| **languageCode** (producer) | The language of the text, as a language code of Amazon Comprehend: en, es, fr, de, it, pt, ar, hi, ja, ko, zh or zh-TW. Some operations support fewer of them, such as detectSyntax and detectToxicContent. It is required for every operation except detectDominantLanguage and classifyDocument, which do not use it. The CamelAwsComprehendLanguageCode header replaces this option. It is not used when pojoRequest is true. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAwsComprehendOperation header replaces this option.

Enum values:

-   detectDominantLanguage
    
-   detectEntities
    
-   detectKeyPhrases
    
-   detectSentiment
    
-   detectSyntax
    
-   detectPiiEntities
    
-   detectToxicContent
    
-   classifyDocument
    
-   containsPiiEntities
    





 | detectDominantLanguage | Comprehend2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as a DetectSentimentRequest for detectSentiment. If true, the producer sends that request as it is, without the languageCode and endpointArn options or their headers, and a body of another type fails. If false, the producer builds the request from the text of the body, the options and the headers. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon Comprehend, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. Amazon Comprehend is not available in every region.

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
| **comprehendClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.comprehend.ComprehendClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | ComprehendClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon Comprehend connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon Comprehend connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon Comprehend uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless comprehendClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless comprehendClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon Comprehend trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Comprehend component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsComprehendOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#OPERATION) | 
The operation that the producer performs, which replaces the operation option. The value is the name of the operation, such as detectSentiment.

Enum values:

-   detectDominantLanguage
    
-   detectEntities
    
-   detectKeyPhrases
    
-   detectSentiment
    
-   detectSyntax
    
-   detectPiiEntities
    
-   detectToxicContent
    
-   classifyDocument
    
-   containsPiiEntities
    





 |  | Comprehend2Operations |
| **CamelAwsComprehendLanguageCode** (producer) Constant: [`LANGUAGE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#LANGUAGE_CODE) | The language code of the text, such as en, which replaces the languageCode option. detectDominantLanguage and classifyDocument do not use it, and it is not used when pojoRequest is true. |  | String |
| **CamelAwsComprehendEndpointArn** (producer) Constant: [`ENDPOINT_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#ENDPOINT_ARN) | The ARN of the Amazon Comprehend endpoint that classifies the text, which replaces the endpointArn option. Only classifyDocument uses it, and it is not used when pojoRequest is true. |  | String |
| **CamelAwsComprehendDetectedLanguage** (producer) Constant: [`DETECTED_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#DETECTED_LANGUAGE) | The RFC 5646 language code, such as en, of the first language in the response of detectDominantLanguage. The header is not set when no language is detected. |  | String |
| **CamelAwsComprehendDetectedLanguageScore** (producer) Constant: [`DETECTED_LANGUAGE_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#DETECTED_LANGUAGE_SCORE) | The confidence score, from 0 to 1, of the language in the CamelAwsComprehendDetectedLanguage header. |  | Float |
| **CamelAwsComprehendDetectedSentiment** (producer) Constant: [`DETECTED_SENTIMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#DETECTED_SENTIMENT) | The sentiment that detectSentiment found in the text: POSITIVE, NEGATIVE, NEUTRAL or MIXED. |  | String |
| **CamelAwsComprehendDetectedSentimentScore** (producer) Constant: [`DETECTED_SENTIMENT_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-comprehend/latest/org/apache/camel/component/aws2/comprehend/Comprehend2Constants.html#DETECTED_SENTIMENT_SCORE) | The confidence scores of detectSentiment for each sentiment: positive, negative, neutral and mixed. |  | SentimentScore |

## Message Body

The message body at each side of the AWS Comprehend component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The text to analyze, for every operation: bytes, a stream or a file are read as text, a Map or a POJO is analyzed as its toString(), so take the text out of it first, and no body fails. With pojoRequest=true the request of the AWS SDK for the operation, such as a DetectSentimentRequest: another body fails. |
| **Producer output** | `list` | 
A List of what is found: the languages for detectDominantLanguage, the default, with the first one and its score in headers, and the entities, key phrases, syntax tokens, PII entities or toxic labels of the other operations. The DetectSentimentResponse of the AWS SDK for detectSentiment, with the sentiment and its scores in headers, and the ClassifyDocumentResponse for classifyDocument. The text is not kept: store it in a variable to analyze it again.

-   With `operation=detectSentiment`: `pojo` (`software.amazon.awssdk.services.comprehend.model.DetectSentimentResponse`)
    
-   With `operation=classifyDocument`: `pojo` (`software.amazon.awssdk.services.comprehend.model.ClassifyDocumentResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).