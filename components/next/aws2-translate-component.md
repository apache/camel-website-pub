# AWS Translate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Translate a text into another language with Amazon Translate.

-   **Category**: Cloud, Management
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-translate.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-translate.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-translate</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-translate-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-translate</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-translate` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

The body is the text, and becomes the translation:

**Java**

```java
from("direct:toGerman")
    .to("aws2-translate:shop?sourceLanguage=en&targetLanguage=de")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:toGerman"/>
  <to uri="aws2-translate:shop?sourceLanguage=en&amp;targetLanguage=de"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:toGerman
      steps:
        - to:
            uri: aws2-translate:shop
            parameters:
              sourceLanguage: en
              targetLanguage: de
        - log:
            message: "${body}"
```

The word `shop` after the colon is only a label.

## Choose the Languages

When you do not know the language of the text, let AWS find it with `autodetectSourceLanguage=true`. When the target depends on the message, leave out the option, and set the header:

**Java**

```java
from("direct:toCustomer")
    .setHeader("CamelAwsTranslateTargetLanguage", simple("${header.language}"))
    .to("aws2-translate:shop?autodetectSourceLanguage=true");
```

**XML**

```xml
<route>
  <from uri="direct:toCustomer"/>
  <setHeader name="CamelAwsTranslateTargetLanguage">
    <simple>${header.language}</simple>
  </setHeader>
  <to uri="aws2-translate:shop?autodetectSourceLanguage=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:toCustomer
      steps:
        - setHeader:
            name: CamelAwsTranslateTargetLanguage
            expression:
              simple:
                expression: "${header.language}"
        - to:
            uri: aws2-translate:shop
            parameters:
              autodetectSourceLanguage: true
```

> **Note**
> The options win over the headers here. A header has no effect when the option is set too.

AWS has a [list of the languages](https://docs.aws.amazon.com/translate/latest/dg/what-is-languages.html) and their codes. To find the language with `autodetectSourceLanguage`, AWS uses Amazon Comprehend, and your user or role needs the right `comprehend:DetectDominantLanguage` too.

To keep your own terms, such as the names of your products, put the names of your [custom terminologies](https://docs.aws.amazon.com/translate/latest/dg/how-custom-terminology.html) into the header `CamelAwsTranslateTerminologyNames`.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-translate.use-default-credentials-provider = true
camel.component.aws2-translate.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `translate:TranslateText`.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:formal")
    .process(e -> e.getMessage().setBody(TranslateTextRequest.builder()
        .sourceLanguageCode("en")
        .targetLanguageCode("de")
        .settings(s -> s.formality(Formality.FORMAL))
        .text(e.getMessage().getBody(String.class))
        .build()))
    .to("aws2-translate:shop?pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Translate endpoint is configured using URI syntax:

```
aws2-translate:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the languages and the text are given by the options, the headers and the body. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autodetectSourceLanguage** (producer) | Whether Amazon Translate detects the language of the text. The producer then sends auto as the source language code, and Amazon Translate detects the language with Amazon Comprehend, which must be available in the region; when the detection has a low confidence, the request fails with a DetectedLanguageLowConfidenceException. The sourceLanguage option and the CamelAwsTranslateSourceLanguage header are then not used, and the detected language is not returned. It is not used when pojoRequest is true. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. translateText is the only operation. The CamelAwsTranslateOperation header replaces this option.

Enum values:

-   translateText
    





 | translateText | Translate2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is a TranslateTextRequest of the AWS SDK, for example to use the formality, profanity or brevity settings, which have no option. If true, the producer sends that request as it is, without the language options, autodetectSourceLanguage or the headers, and a body of another type fails. If false, the producer builds the request from the text of the body, the options and the headers. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon Translate, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. Amazon Translate is not available in every region.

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
| **sourceLanguage** (producer) | The language code of the text to translate, such as en, fr-CA or zh-TW, from the supported languages of Amazon Translate, or auto to let Amazon Translate detect the language. If not set, the CamelAwsTranslateSourceLanguage header is used, and the producer fails when neither is set. It is not used when autodetectSourceLanguage or pojoRequest is true. |  | String |
| **targetLanguage** (producer) | The language code of the language to translate the text into, such as de, fr-CA or zh-TW, from the supported languages of Amazon Translate. If not set, the CamelAwsTranslateTargetLanguage header is used, and the producer fails when neither is set. It is not used when pojoRequest is true. |  | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **translateClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.translate.TranslateClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | TranslateClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon Translate connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon Translate connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon Translate uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless translateClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless translateClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon Translate trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-translate.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autodetectSourceLanguage** (producer) | Whether Amazon Translate detects the language of the text. The producer then sends auto as the source language code, and Amazon Translate detects the language with Amazon Comprehend, which must be available in the region; when the detection has a low confidence, the request fails with a DetectedLanguageLowConfidenceException. The sourceLanguage option and the CamelAwsTranslateSourceLanguage header are then not used, and the detected language is not returned. It is not used when pojoRequest is true. | false | boolean |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Translate2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
**Required** The operation that the producer performs. translateText is the only operation. The CamelAwsTranslateOperation header replaces this option.

Enum values:

-   translateText
    





 | translateText | Translate2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is a TranslateTextRequest of the AWS SDK, for example to use the formality, profanity or brevity settings, which have no option. If true, the producer sends that request as it is, without the language options, autodetectSourceLanguage or the headers, and a body of another type fails. If false, the producer builds the request from the text of the body, the options and the headers. | false | boolean |
| **region** (producer) | 

The AWS region of Amazon Translate, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. Amazon Translate is not available in every region.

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
| **sourceLanguage** (producer) | The language code of the text to translate, such as en, fr-CA or zh-TW, from the supported languages of Amazon Translate, or auto to let Amazon Translate detect the language. If not set, the CamelAwsTranslateSourceLanguage header is used, and the producer fails when neither is set. It is not used when autodetectSourceLanguage or pojoRequest is true. |  | String |
| **targetLanguage** (producer) | The language code of the language to translate the text into, such as de, fr-CA or zh-TW, from the supported languages of Amazon Translate. If not set, the CamelAwsTranslateTargetLanguage header is used, and the producer fails when neither is set. It is not used when pojoRequest is true. |  | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **translateClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.translate.TranslateClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | TranslateClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon Translate connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon Translate connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon Translate uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless translateClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless translateClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon Translate trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Translate component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsTranslateSourceLanguage** (producer) Constant: [`SOURCE_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-translate/latest/org/apache/camel/component/aws2/translate/Translate2Constants.html#SOURCE_LANGUAGE) | The language code of the text to translate, such as en or zh-TW, or auto to let Amazon Translate detect the language. It is used only when the sourceLanguage option is not set, and not when autodetectSourceLanguage or pojoRequest is true. |  | String |
| **CamelAwsTranslateTargetLanguage** (producer) Constant: [`TARGET_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-translate/latest/org/apache/camel/component/aws2/translate/Translate2Constants.html#TARGET_LANGUAGE) | The language code of the language to translate the text into, such as de or zh-TW. It is used only when the targetLanguage option is not set, and not when pojoRequest is true. |  | String |
| **CamelAwsTranslateTerminologyNames** (producer) Constant: [`TERMINOLOGY_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-translate/latest/org/apache/camel/component/aws2/translate/Translate2Constants.html#TERMINOLOGY_NAMES) | The names of the custom terminologies that Amazon Translate applies to the translation, as a Collection of String, a String array, or a String with one name or names separated by commas. Amazon Translate accepts one custom terminology per request. It is not used when pojoRequest is true. |  | Collection |
| **CamelAwsTranslateOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-translate/latest/org/apache/camel/component/aws2/translate/Translate2Constants.html#OPERATION) | 
The operation that the producer performs, which replaces the operation option. The only value is translateText.

Enum values:

-   translateText
    





 |  | Translate2Operations |

## Message Body

The message body at each side of the AWS Translate component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The text to translate: bytes, a stream or a file are read as text, a Map or a POJO is translated as its toString(), so take the text out of it first, and no body fails. With pojoRequest=true the body is a TranslateTextRequest of the AWS SDK: another body fails. |
| **Producer output** | `text` (`java.lang.String`) | The translated text. The source language that AWS detects with autodetectSourceLanguage=true is not kept. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).