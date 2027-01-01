# Alibaba Short Message Service (SMS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Alibaba Cloud SMS component allows you to send SMS messages using approved templates and sign names.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/alibaba-sms.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`serviceKeys`](#_endpoint_query_option_serviceKeys)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-alibaba-sms</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-alibaba-sms-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-alibaba-sms` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```none
alibaba-sms:operation[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Usage

### Operations

The component supports the following operations:

-   `sendSms` - send an SMS message (producer)
    

### Result of sendSms

Only the `Code` `OK` means success, so the producer fails the exchange for any other `Code`, or none. It throws a `com.aliyun.tea.TeaException` in the form that the SDK throws for an HTTP status from 400 to 599. `getCode()` of the exception gives the `Code`, and `getData()` holds the fields of the response, such as `BizId` and `RequestId`.

### Producer example

**Java**

```java
from("direct:start")
    .to("alibaba-sms:sendSms?phoneNumbers=13800138000&signName=MySign&templateCode=SMS_123456&templateParam={\"code\":\"1234\"}&region=cn-hangzhou&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: alibaba-sms:sendSms
            parameters:
              phoneNumbers: "13800138000"
              signName: MySign
              templateCode: SMS_123456
              templateParam: '{"code":"1234"}'
              region: cn-hangzhou
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

## Examples

For more examples, see the unit tests in the `camel-alibaba-sms` module.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Alibaba Short Message Service (SMS) endpoint is configured using URI syntax:

```
alibaba-sms:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAlibabaSmsOperation header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option.

Enum values:

-   sendSms
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpoint** (producer) | The endpoint of Short Message Service, which is a host name without http:// or https://. The producer sends requests to it over HTTPS. If not set, the region option determines the endpoint, and one of the two is required. Not used when the smsClient option is set or autowired. |  | String |
| **outId** (producer) | The external transaction ID of the SMS message. The CamelAlibabaSmsOutId header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. If none of the three is set, the producer adds no external transaction ID to the request. |  | String |
| **phoneNumbers** (producer) | The phone numbers of the recipients, which are separated by commas. Short Message Service accepts at most 1000 phone numbers. The CamelAlibabaSmsPhoneNumbers header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. One of the three is required. |  | String |
| **region** (producer) | The region ID of Short Message Service, for example cn-hangzhou. Only used when the endpoint option is not set, to determine the endpoint of Short Message Service. One of the two options is required. Not used when the smsClient option is set or autowired. |  | String |
| **signName** (producer) | The sign name of the SMS message. The value must be an approved sign name. The CamelAlibabaSmsSignName header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. One of the three is required. |  | String |
| **templateCode** (producer) | The template code of the SMS message. The value must be the code of an approved template. The CamelAlibabaSmsTemplateCode header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. One of the three is required. |  | String |
| **templateParam** (producer) | The template parameters of the SMS message as a JSON string. The JSON string must provide a value for each variable of the template. The CamelAlibabaSmsTemplateParam header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. If none of the three is set, the producer adds no template parameters to the request. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **smsClient** (advanced) | **Autowired** To use a custom com.aliyun.dysmsapi20170525.Client. The producer sends its requests with this client, and the region, endpoint, accessKey, secretKey and serviceKeys options are not used. If no client is set or autowired, the Camel endpoint creates a client from these options. It creates this client when the producer processes its first message. |  | Client |
| **accessKey** (security) | The AccessKey ID of the AccessKey pair for the requests that the producer sends to Short Message Service. If not set, the accessKey of the serviceKeys option is used, and one of the two is required. Not used when the smsClient option is set or autowired. |  | String |
| **secretKey** (security) | The AccessKey secret of the AccessKey pair for the requests that the producer sends to Short Message Service. If not set, the secretKey of the serviceKeys option is used, and one of the two is required. Not used when the smsClient option is set or autowired. |  | String |
| **serviceKeys** (security) | The AccessKey pair as an org.apache.camel.component.alibaba.common.models.ServiceKeys. Its accessKey is the AccessKey ID and its secretKey is the AccessKey secret. Each of the two is used when the option of the same name is not set. Not used when the smsClient option is set or autowired. |  | ServiceKeys |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.alibaba-sms.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Alibaba Short Message Service (SMS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAlibabaSmsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#OPERATION) | 
The operation that the producer performs. This header replaces the operation option. If this header is not set, an exchange property of the same name replaces the operation option.

Enum values:

-   sendSms
    





 |  | String |
| **CamelAlibabaSmsPhoneNumbers** (producer) Constant: [`PHONE_NUMBERS`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#PHONE_NUMBERS) | The phone numbers of the recipients, which are separated by commas. Short Message Service accepts at most 1000 phone numbers. This header replaces the phoneNumbers option. If this header is not set, an exchange property of the same name replaces the phoneNumbers option. |  | String |
| **CamelAlibabaSmsSignName** (producer) Constant: [`SIGN_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#SIGN_NAME) | The sign name of the SMS message. The value must be an approved sign name. This header replaces the signName option. If this header is not set, an exchange property of the same name replaces the signName option. |  | String |
| **CamelAlibabaSmsTemplateCode** (producer) Constant: [`TEMPLATE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#TEMPLATE_CODE) | The template code of the SMS message. The value must be the code of an approved template. This header replaces the templateCode option. If this header is not set, an exchange property of the same name replaces the templateCode option. |  | String |
| **CamelAlibabaSmsTemplateParam** (producer) Constant: [`TEMPLATE_PARAM`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#TEMPLATE_PARAM) | The template parameters of the SMS message as a JSON string. The JSON string must provide a value for each variable of the template. This header replaces the templateParam option. If this header is not set, an exchange property of the same name replaces the templateParam option. |  | String |
| **CamelAlibabaSmsOutId** (producer) Constant: [`OUT_ID`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#OUT_ID) | The external transaction ID of the SMS message. This header replaces the outId option. If this header is not set, an exchange property of the same name replaces the outId option. |  | String |
| **CamelAlibabaSmsRequestId** (producer) Constant: [`REQUEST_ID`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-sms/latest/org/apache/camel/component/alibaba/sms/constants/SMSHeaders.html#REQUEST_ID) | The request ID that Short Message Service returns in the response to the operation. The producer removes it before a request, and sets it from a response with the Code OK. |  | String |

## Message Body

The message body at each side of the Alibaba Short Message Service (SMS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: sendSms takes the phone numbers, sign name, template code, template parameters and external transaction ID from options, from headers such as CamelAlibabaSmsTemplateParam, or from exchange properties of the same names. |
| **Producer output** | `map` | A Map of the response: the statusCode, and the code, message, bizId and requestId the service returns. The producer fails the exchange with a com.aliyun.tea.TeaException for a Code other than OK, or none. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).