# AWS Simple Email Service (SES)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send mails with Amazon SES.

-   **Category**: Cloud, Mail
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-ses.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-ses.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-ses</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-ses-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-ses</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-ses` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (24) | [Component Options](#_generated_component) (27) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

This route sends the body of the message as a mail:

**Java**

```java
from("direct:sendMail")
    .setHeader("CamelAwsSesTo", simple("${header.customerMail}"))
    .setHeader("CamelAwsSesSubject", simple("Your order ${header.orderId}"))
    .to("aws2-ses:shop@example.com");
```

**XML**

```xml
<route>
  <from uri="direct:sendMail"/>
  <setHeader name="CamelAwsSesTo">
    <simple>${header.customerMail}</simple>
  </setHeader>
  <setHeader name="CamelAwsSesSubject">
    <simple>Your order ${header.orderId}</simple>
  </setHeader>
  <to uri="aws2-ses:shop@example.com"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sendMail
      steps:
        - setHeader:
            name: CamelAwsSesTo
            expression:
              simple:
                expression: "${header.customerMail}"
        - setHeader:
            name: CamelAwsSesSubject
            expression:
              simple:
                expression: "Your order ${header.orderId}"
        - to:
            uri: aws2-ses:shop@example.com
```

The address of the sender is in the endpoint. SES sends only for senders that you have [verified](https://docs.aws.amazon.com/ses/latest/dg/verify-addresses-and-domains.html): an address, or a whole domain. A new account is in the _sandbox_, and can send only to verified addresses too.

The receiver and the subject can also be options, such as `aws2-ses:shop@example.com?to=boss@example.com&subject=Report`. Write several addresses with commas between them. After the call, the header `CamelAwsSesMessageId` has the ID of the mail.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-ses.use-default-credentials-provider = true
camel.component.aws2-ses.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `ses:SendEmail` and `ses:SendRawEmail`.

## HTML and Attachments

**For HTML**, set the header `CamelAwsSesHtmlEmail` to `true`. The body is then the HTML of the mail.

**For attachments**, or for a mail with both text and HTML, build the mail with Jakarta Mail. SES sends it as it is:

_Java-only: the mail is an object of Jakarta Mail_

```java
from("direct:sendInvoice")
    .process(e -> {
        MimeBodyPart text = new MimeBodyPart();
        text.setText("Here is your invoice.");
        MimeBodyPart pdf = new MimeBodyPart();
        pdf.attachFile("invoices/1001.pdf");

        MimeMessage mail = new MimeMessage((Session) null);
        mail.setFrom("shop@example.com");
        mail.setRecipients(Message.RecipientType.TO, "anna@example.com");
        mail.setSubject("Invoice 1001");
        mail.setContent(new MimeMultipart(text, pdf));
        e.getMessage().setBody(mail);
    })
    .to("aws2-ses:shop@example.com");
```

Here, the subject is the one of the mail, and the option and the header are not used. SES sends it to the receivers in the mail. But when you also set `to`, `cc` or `bcc`, as an option or a header, **only these** get it.

If you have such a mail with attachments already, the [Mail](mail-component.md) component can send it too, with the [SMTP server of SES](https://docs.aws.amazon.com/ses/latest/dg/send-email-smtp.html).

 
| The body is | What SES sends |
| --- | --- |
| A text, or something that Camel can turn into a text | A simple mail with your options and headers |
| A `jakarta.mail.Message`, or a `RawMessage` of the AWS library | This mail |
| A `SendRawEmailRequest` of the AWS library | This request. The options and headers are not used |

Without a body, the route fails, and no mail is sent.

## Health Check

With `camel.health.producers-enabled = true`, there is a health check for each endpoint. It needs the right `ses:GetSendStatistics`. Without it, the check is down with `AccessDenied`, although your mails are sent.

AWS allows few of these calls, so with many endpoints the check can be down because of this. To turn it off, set `camel.component.aws2-ses.health-check-producer-enabled = false`. See [Health Check](../../manual/health-check.md).

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Simple Email Service (SES) endpoint is configured using URI syntax:

```
aws2-ses:from
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **from** (producer) | **Required** The email address of the sender, which is the source of the mail. Amazon SES sends only from a verified identity: the address itself or its domain must be verified. The CamelAwsSesFrom header replaces it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bcc** (producer) | The email addresses of the Bcc (blind carbon copy) recipients, as a comma-separated list. The CamelAwsSesBcc header replaces this option. For a raw mail, see the to option. |  | String |
| **cc** (producer) | The email addresses of the Cc (carbon copy) recipients, as a comma-separated list. The CamelAwsSesCc header replaces this option. For a raw mail, see the to option. |  | String |
| **configurationSet** (producer) | The name of the configuration set of Amazon SES to send the mail with, for example to publish its sending events. The CamelAwsSesConfigurationSet header replaces this option. It is used for a raw mail too. |  | String |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (producer) | 
The AWS region of Amazon SES, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. The sender identity must be verified in this region.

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
| **replyToAddresses** (producer) | The reply-to email addresses of the mail, as a comma-separated list. The CamelAwsSesReplyToAddresses header replaces this option. It is not used for a raw mail. |  | String |
| **returnPath** (producer) | The email address that Amazon SES forwards bounces and complaints to when email feedback forwarding is enabled. The address itself or its domain must be verified in Amazon SES. The CamelAwsSesReturnPath header replaces this option. It is not used for a raw mail. |  | String |
| **subject** (producer) | The subject of the mail. The CamelAwsSesSubject header replaces this option. Amazon SES requires a subject, unless the body is a raw mail, which has its own subject and does not use this option. |  | String |
| **to** (producer) | The email addresses of the To recipients, as a comma-separated list. The CamelAwsSesTo header replaces this option. For a raw mail, the addresses of the to, cc and bcc options are the recipients that Amazon SES sends the mail to, and the To, Cc and Bcc headers of the mail stay as they are. When none is set, Amazon SES sends a raw mail to the recipients in its To, Cc and Bcc headers. |  | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonSESClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ses.SesClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | SesClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon SES connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon SES connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon SES uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonSESClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonSESClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon SES trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-ses.`

All 27 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bcc** (producer) | The email addresses of the Bcc (blind carbon copy) recipients, as a comma-separated list. The CamelAwsSesBcc header replaces this option. For a raw mail, see the to option. |  | String |
| **cc** (producer) | The email addresses of the Cc (carbon copy) recipients, as a comma-separated list. The CamelAwsSesCc header replaces this option. For a raw mail, see the to option. |  | String |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Ses2Configuration |
| **configurationSet** (producer) | The name of the configuration set of Amazon SES to send the mail with, for example to publish its sending events. The CamelAwsSesConfigurationSet header replaces this option. It is used for a raw mail too. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (producer) | 
The AWS region of Amazon SES, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. The sender identity must be verified in this region.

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
| **replyToAddresses** (producer) | The reply-to email addresses of the mail, as a comma-separated list. The CamelAwsSesReplyToAddresses header replaces this option. It is not used for a raw mail. |  | String |
| **returnPath** (producer) | The email address that Amazon SES forwards bounces and complaints to when email feedback forwarding is enabled. The address itself or its domain must be verified in Amazon SES. The CamelAwsSesReturnPath header replaces this option. It is not used for a raw mail. |  | String |
| **subject** (producer) | The subject of the mail. The CamelAwsSesSubject header replaces this option. Amazon SES requires a subject, unless the body is a raw mail, which has its own subject and does not use this option. |  | String |
| **to** (producer) | The email addresses of the To recipients, as a comma-separated list. The CamelAwsSesTo header replaces this option. For a raw mail, the addresses of the to, cc and bcc options are the recipients that Amazon SES sends the mail to, and the To, Cc and Bcc headers of the mail stay as they are. When none is set, Amazon SES sends a raw mail to the recipients in its To, Cc and Bcc headers. |  | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **amazonSESClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.ses.SesClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | SesClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon SES connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon SES connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon SES uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonSESClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonSESClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon SES trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Simple Email Service (SES) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsSesFrom** (producer) Constant: [`FROM`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#FROM) | The email address of the sender. It replaces the from of the endpoint. |  | String |
| **CamelAwsSesMessageId** (producer) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#MESSAGE_ID) | The ID of the mail that Amazon SES returns, which the producer sets after sending the mail. |  | String |
| **CamelAwsSesReplyToAddresses** (producer) Constant: [`REPLY_TO_ADDRESSES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#REPLY_TO_ADDRESSES) | The reply-to email addresses of the mail, as a comma-separated list. It replaces the replyToAddresses option. It is not used for a raw mail. |  | String |
| **CamelAwsSesReturnPath** (producer) Constant: [`RETURN_PATH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#RETURN_PATH) | The email address that Amazon SES forwards bounces and complaints to when email feedback forwarding is enabled. It replaces the returnPath option. It is not used for a raw mail. |  | String |
| **CamelAwsSesSubject** (producer) Constant: [`SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#SUBJECT) | The subject of the mail. It replaces the subject option. It is not used for a raw mail. |  | String |
| **CamelAwsSesTo** (producer) Constant: [`TO`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#TO) | The email addresses of the To recipients, as a comma-separated list. It replaces the to option. |  | String |
| **CamelAwsSesCc** (producer) Constant: [`CC`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#CC) | The email addresses of the Cc (carbon copy) recipients, as a comma-separated list. It replaces the cc option. |  | String |
| **CamelAwsSesBcc** (producer) Constant: [`BCC`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#BCC) | The email addresses of the Bcc (blind carbon copy) recipients, as a comma-separated list. It replaces the bcc option. |  | String |
| **CamelAwsSesTags** (producer) Constant: [`TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#TAGS) | The message tags of the mail, as a Map of tag name to tag value. Amazon SES includes them in the sending events that a configuration set publishes. It is used for a raw mail too. |  | Map |
| **CamelAwsSesHtmlEmail** (producer) Constant: [`HTML_EMAIL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#HTML_EMAIL) | Whether the body is the HTML of the mail instead of its plain text, which it is when the header is not set. It is not used for a raw mail. |  | Boolean |
| **CamelAwsSesConfigurationSet** (producer) Constant: [`CONFIGURATION_SET`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ses/latest/org/apache/camel/component/aws2/ses/Ses2Constants.html#CONFIGURATION_SET) | The name of the configuration set of Amazon SES to send the mail with. It replaces the configurationSet option. |  | String |

## Message Body

The message body at each side of the AWS Simple Email Service (SES) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The text of the mail, or its HTML with the CamelAwsSesHtmlEmail header set to true: bytes, a stream or a file are read as text, and a Map or a POJO is sent as its toString(), so marshal it first. A jakarta.mail Message or a RawMessage is sent as a raw mail as it is, a SendRawEmailRequest is sent as the request, and no body fails. |
| **Producer output** | `unchanged` | Unchanged, with the id of the mail in the CamelAwsSesMessageId header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).