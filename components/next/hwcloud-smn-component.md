# Huawei Simple Message Notification (SMN)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Huawei Cloud Simple Message Notification (SMN) component allows you to integrate with [SMN](https://www.huaweicloud.com/intl/en-us/product/smn.html) provided by Huawei Cloud.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/huaweicloud-smn.md), [Quarkus](../../camel-quarkus/next/reference/extensions/huaweicloud-smn.md) (JVM only)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`serviceKeys`](#_endpoint_query_option_serviceKeys), [`proxyPassword`](#_endpoint_query_option_proxyPassword), [`proxyUser`](#_endpoint_query_option_proxyUser)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-huaweicloud-smn</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-huaweicloud-smn-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-huaweicloud-smn</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-huaweicloud-smn` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

To send a notification.

```
hwcloud-smn:service[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (15) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Usage

### Message properties evaluated by the SMN producer

  
| Property | Type | Description |
| --- | --- | --- |
| `CamelHwCloudSmnSubject` | `String` | Subject tag for the outgoing notification. When not set, the message is published without a subject |
| `CamelHwCloudSmnTopic` | `String` | Smn topic into which the message is to be posted |
| `CamelHwCloudSmnMessageTtl` | `Integer` | Validity of the posted notification message in seconds, which replaces the `messageTtl` option. A `String` or a `Long` is converted |
| `CamelHwCloudSmnTemplateTags` | `Map<String, String>` | Contains `K,V` pairs of tags and values when using operation `publishAsTemplatedMessage` |
| `CamelHwCloudSmnTemplateName` | `String` | Name of the template to use while using operation `publishAsTemplatedMessage` |

### Message properties set by the SMN producer

  
| Property | Type | Description |
| --- | --- | --- |
| `CamelHwCloudSmnMessageId` | `String` | Unique message id returned by Simple Message Notification server after processing the request |
| `CamelHwCloudSmnRequestId` | `String` | Unique request id returned by Simple Message Notification server after processing the request |
| `CamelHwCloudSmnMesssageId` | `String` | **Deprecated**: the message id under a name with a typo (three s). Use `CamelHwCloudSmnMessageId` instead. |

### Message body

The body of the message is the message to publish, as text. A `String` is published as it is, and bytes, a stream or a file are read as text. An XML `Source` or a DOM node is published as its XML text. A `Map`, a `List` or a POJO is published as JSON. The `publishAsTextMessage` operation fails when there is no body, while `publishAsTemplatedMessage` can have no body.

The body of the message is not changed by the producer.

### Supported list of smn services and corresponding operations

 
| Service | Operations |
| --- | --- |
| `publishMessageService` | publishAsTextMessage, publishAsTemplatedMessage |

### Inline Configuration of route

#### publishAsTextMessage

**Java**

```java
from("direct:triggerRoute")
    .setProperty(SmnProperties.NOTIFICATION_SUBJECT, constant("Notification Subject"))
    .setProperty(SmnProperties.NOTIFICATION_TOPIC_NAME, constant("reji-test"))
    .setProperty(SmnProperties.NOTIFICATION_TTL, constant(60))
    .to("hwcloud-smn:publishMessageService?operation=publishAsTextMessage&accessKey=*********&secretKey=********&projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4");
```

**XML**

```xml
<route>
  <from uri="direct:triggerRoute"/>
  <setProperty name="CamelHwCloudSmnSubject">
    <constant>this is my subjectline</constant>
  </setProperty>
  <setProperty name="CamelHwCloudSmnTopic">
    <constant>reji-test</constant>
  </setProperty>
  <setProperty name="CamelHwCloudSmnMessageTtl">
    <constant>60</constant>
  </setProperty>
  <to uri="hwcloud-smn:publishMessageService?operation=publishAsTextMessage&amp;accessKey=*********&amp;secretKey=********&amp;projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&amp;region=cn-north-4"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:triggerRoute
      steps:
        - setProperty:
            name: CamelHwCloudSmnSubject
            expression:
              constant:
                expression: this is my subjectline
        - setProperty:
            name: CamelHwCloudSmnTopic
            expression:
              constant:
                expression: reji-test
        - setProperty:
            name: CamelHwCloudSmnMessageTtl
            expression:
              constant:
                expression: "60"
        - to:
            uri: hwcloud-smn:publishMessageService
            parameters:
              operation: publishAsTextMessage
              accessKey: "*********"
              secretKey: "********"
              projectId: 9071a38e7f6a4ba7b7bcbeb7d4ea6efc
              region: cn-north-4
```

### publishAsTemplatedMessage

_Java-only: requires Java Map variable for template tags_

```java
from("direct:triggerRoute")
.setProperty("CamelHwCloudSmnSubject", constant("This is my subjectline"))
.setProperty("CamelHwCloudSmnTopic", constant("reji-test"))
.setProperty("CamelHwCloudSmnMessageTtl", constant(60))
.setProperty("CamelHwCloudSmnTemplateTags", constant(tags))
.setProperty("CamelHwCloudSmnTemplateName", constant("hello-template"))
.to("hwcloud-smn:publishMessageService?operation=publishAsTemplatedMessage&accessKey=*********&secretKey=********&projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4")
```

### Using ServiceKey configuration Bean

Access key and secret keys are required to authenticate against cloud smn service. You can avoid having them being exposed and scattered over in your endpoint uri by wrapping them inside a bean of class `` `org.apache.camel.component.huaweicloud.common.models.ServiceKeys` ``. Add it to the registry and let camel look it up by referring the object via endpoint query parameter `` `serviceKeys` ``. Check the following code snippets

```xml
<bean name="myServiceKeyConfig" type="org.apache.camel.component.huaweicloud.common.models.ServiceKeys">
  <properties>
    <property key="accessKey" value="your_access_key"/>
    <property key="secretKey" value="your_secret_key"/>
  </properties>
</bean>
```

_Java-only: requires Java constants and test configuration properties_

```java
from("direct:triggerRoute")
 .setProperty(SmnProperties.NOTIFICATION_SUBJECT, constant("Notification Subject"))
 .setProperty(SmnProperties.NOTIFICATION_TOPIC_NAME, constant(testConfiguration.getProperty("topic")))
 .setProperty(SmnProperties.NOTIFICATION_TTL, constant(60))
 .to("hwcloud-smn:publishMessageService?operation=publishAsTextMessage&projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4&serviceKeys=#myServiceKeyConfig")
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Huawei Simple Message Notification (SMN) endpoint is configured using URI syntax:

```
hwcloud-smn:smnService
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **smnService** (producer) | 
**Required** The SMN service that the producer calls. Only publishMessageService is supported.

Enum values:

-   publishMessageService
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpoint** (producer) | The endpoint URL of SMN, for example [https://smn.cn-north-4.myhuaweicloud.com](https://smn.cn-north-4.myhuaweicloud.com). When set, the client uses it instead of the endpoint of the region option. The region option is still needed for the URN of the topic. |  | String |
| **messageTtl** (producer) | The time to live of the published message in seconds, after which SMN no longer delivers it. SMN accepts at most 86400 (one day). The CamelHwCloudSmnMessageTtl exchange property replaces this option. | 3600 | int |
| **operation** (producer) | 
**Required** The operation that the producer performs: publishAsTextMessage or publishAsTemplatedMessage. The CamelHwCloudSmnOperation exchange property replaces this option.

Enum values:

-   publishAsTextMessage
    
-   publishAsTemplatedMessage
    





 |  | String |
| **projectId** (producer) | **Required** The ID of the Huawei Cloud project of the topic. The producer uses it in the URN of the topic and in the credentials of the requests. |  | String |
| **region** (producer) | **Required** The region ID of SMN, for example cn-north-4. The producer uses it in the URN of the topic, and to find the endpoint of SMN when the endpoint option is not set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **proxyHost** (proxy) | The host name or IP address of the proxy server. The producer uses a proxy only when this option is set. |  | String |
| **proxyPassword** (proxy) | The password to authenticate with the proxy server. It is used only when the proxyHost and proxyUser options are set. |  | String |
| **proxyPort** (proxy) | The port of the proxy server. It is used only when the proxyHost option is set. |  | int |
| **proxyUser** (proxy) | The user name to authenticate with the proxy server. It is used only when the proxyHost option is set. |  | String |
| **accessKey** (security) | The access key ID (AK) of the Huawei Cloud credentials. If not set, the accessKey of the serviceKeys option is used. |  | String |
| **ignoreSslVerification** (security) | Whether to skip the verification of the TLS certificate of the server. This makes the connection insecure: use it only for testing. | false | boolean |
| **secretKey** (security) | The secret access key (SK) of the Huawei Cloud credentials. If not set, the secretKey of the serviceKeys option is used. |  | String |
| **serviceKeys** (security) | The AK/SK pair as an org.apache.camel.component.huaweicloud.common.models.ServiceKeys. Its accessKey and its secretKey are each used when the option of the same name is not set. |  | ServiceKeys |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hwcloud-smn.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Huawei Simple Message Notification (SMN) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
The message to publish, as text: bytes, a stream or a file are read as text, an XML Source or a DOM node as its XML text, and a Map, a List or a POJO is published as JSON. No body fails for publishAsTextMessage, while publishAsTemplatedMessage can have no body, with the template from the CamelHwCloudSmnTemplateName exchange property. The topic comes from the CamelHwCloudSmnTopic exchange property.

-   With `operation=publishAsTemplatedMessage`: `text`, `bytes`, `stream`, `file`, `map`, `list`, `pojo` or `null`
    





 |
| **Producer output** | `unchanged` | Unchanged, with the ids of the message and of the request in the CamelHwCloudSmnMessageId and CamelHwCloudSmnRequestId exchange properties. The message id is also in the deprecated CamelHwCloudSmnMesssageId exchange property. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).