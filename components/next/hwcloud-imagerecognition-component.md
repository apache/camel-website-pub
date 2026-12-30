# Huawei Cloud Image Recognition

**Since Camel 3.12**

**Only producer is supported**

Huawei Cloud Image Recognition component allows you to integrate with [Image Recognition](https://www.huaweicloud.com/intl/en-us/product/image.html) provided by Huawei Cloud.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-huaweicloud-imagerecognition</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

```text
hwcloud-imagerecognition:operation[?options]
```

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

The Huawei Cloud Image Recognition component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Huawei Cloud Image Recognition endpoint is configured using URI syntax:

hwcloud-imagerecognition:operation

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs: celebrityRecognition to recognize the celebrities in the image, or tagRecognition to return tags for the objects, scenes and concepts in the image.

Enum values:

-   celebrityRecognition
    
-   tagRecognition
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accessKey** (producer) | The access key ID (AK) of the Huawei Cloud account, which signs the requests to Image Recognition. If not set, the accessKey of the serviceKeys option is used. |  | String |
| **endpoint** (producer) | The URL of Image Recognition, for example [https://image.cn-north-4.myhuaweicloud.com](https://image.cn-north-4.myhuaweicloud.com). If set, the region option is not used. |  | String |
| **imageContent** (producer) | The image as a Base64 string, in JPG, PNG or BMP format and at most 10 MB. The CamelHwCloudImageContent exchange property replaces this option. Set this option or imageUrl; if both are set, the producer sends both to Image Recognition. |  | String |
| **imageUrl** (producer) | The URL of the image: a public HTTP or HTTPS URL, or the URL of an object in Object Storage Service (OBS) that Image Recognition is authorized to read. The CamelHwCloudImageUrl exchange property replaces this option. Set this option or imageContent; if both are set, the producer sends both to Image Recognition. |  | String |
| **projectId** (producer) | **Required** The ID of the Huawei Cloud project that the requests to Image Recognition are made in. |  | String |
| **proxyHost** (producer) | The host name or IP address of the proxy server for the requests to Image Recognition. If not set, no proxy is used. |  | String |
| **proxyPassword** (producer) | The password for the authentication with the proxy server. It is used only when the proxyHost and proxyUser options are set. |  | String |
| **proxyPort** (producer) | The port of the proxy server. It is used only when the proxyHost option is set. |  | int |
| **proxyUser** (producer) | The user name for the authentication with the proxy server. It is used only when the proxyHost option is set. |  | String |
| **region** (producer) | The region ID of Image Recognition, for example cn-north-4. If the endpoint option is not set, the producer looks up the endpoint of this region in the Huawei Cloud SDK, and fails for a region that the SDK does not know. |  | String |
| **secretKey** (producer) | The secret access key (SK) of the Huawei Cloud account, which signs the requests to Image Recognition. If not set, the secretKey of the serviceKeys option is used. |  | String |
| **serviceKeys** (producer) | The access key and secret key as an org.apache.camel.component.huaweicloud.common.models.ServiceKeys. Its accessKey and its secretKey are each used when the option of the same name is not set. |  | ServiceKeys |
| **tagLanguage** (producer) | 
The language of the tags that tagRecognition returns: zh for Chinese or en for English. The CamelHwCloudImageTagLanguage exchange property replaces this option. The producer rejects any other value.

Enum values:

-   zh
    
-   en
    





 | zh | String |
| **tagLimit** (producer) | The maximum number of tags that tagRecognition returns. The CamelHwCloudImageTagLimit exchange property replaces this option. | 50 | int |
| **threshold** (producer) | The minimum confidence score of a returned result: from 0 to 100 for tagRecognition (60 if not set), and from 0 to 1 for celebrityRecognition (0.48 if not set). The CamelHwCloudImageThreshold exchange property replaces this option. The producer rejects a value outside the range of the operation. |  | float |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **imageClient** (advanced) | An existing ImageClient for the producer to use, usually a reference to a bean in the registry. When it is set, the producer does not create a client, so the endpoint, region, proxy and ignoreSslVerification options do not configure one, and the accessKey, secretKey and serviceKeys options are not needed. |  | ImageClient |
| **ignoreSslVerification** (security) | Whether to skip the verification of the TLS certificate of Image Recognition. This is unsafe, and meant for testing only. | false | boolean |

## Message Body

The message body at each side of the Huawei Cloud Image Recognition component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used, not even for the image: the image comes from the imageContent option or the CamelHwCloudImageContent exchange property as base64, or from the imageUrl option or the CamelHwCloudImageUrl exchange property as a URL. |
| **Producer output** | `list` or `pojo` | 
The result of the Huawei Cloud SDK: for celebrityRecognition a List with a CelebrityRecognitionResultBody per celebrity found, and for tagRecognition an ImageTaggingResponseResult with the tags.

-   With `operation=celebrityRecognition`: `list` (`java.util.List<com.huaweicloud.sdk.image.v2.model.CelebrityRecognitionResultBody>`)
    
-   With `operation=tagRecognition`: `pojo` (`com.huaweicloud.sdk.image.v2.model.ImageTaggingResponseResult`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

> **Note**
> When using imageContent option, we suggest you use RAW(image\_base64\_value) to avoid encoding issue.

## Usage

### Message properties evaluated by the Image Recognition producer

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelHwCloudImageContent` | `String` | The Base64 character string converted from the image |
| `CamelHwCloudImageUrl` | `String` | The URL of an image |
| `CamelHwCloudImageTagLimit` | `Integer` | The maximum number of the returned tags when the operation is tagRecognition |
| `CamelHwCloudImageTagLanguage` | `String` | The language of the returned tags when the operation is tagRecognition |
| `CamelHwCloudImageThreshold` | `Float` | The threshold of confidence. |

### List of Supported Image Recognition Operations

-   celebrityRecognition - to analyze and identify the political figures, stars and online celebrities contained in the picture, and return the person information and face coordinates
    
-   tagRecognition - to recognize hundreds of scenes and thousands of objects and their properties in natural images
    

### Inline Configuration of route

#### celebrityRecognition

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:triggerRoute")
  .setProperty(ImageRecognitionProperties.IMAGE_URL, constant("https://xxxx"))
  .setProperty(ImageRecognitionProperties.THRESHOLD, constant(0.5))
  .to("hwcloud-imagerecognition:celebrityRecognition?accessKey=*********&secretKey=********&projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4")
```

```xml
<route>
  <from uri="direct:triggerRoute"/>
  <setProperty name="CamelHwCloudImageUrl">
    <constant>https://xxxx</constant>
  </setProperty>
  <setProperty name="CamelHwCloudImageThreshold">
    <constant>0.5</constant>
  </setProperty>
  <to uri="hwcloud-imagerecognition:celebrityRecognition?accessKey=*********&amp;secretKey=********&amp;projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&amp;region=cn-north-4"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:triggerRoute
      steps:
        - setProperty:
            name: CamelHwCloudImageUrl
            expression:
              constant:
                expression: https://xxxx
        - setProperty:
            name: CamelHwCloudImageThreshold
            expression:
              constant:
                expression: "0.5"
        - to:
            uri: hwcloud-imagerecognition:celebrityRecognition
            parameters:
              accessKey: "*********"
              secretKey: "********"
              projectId: 9071a38e7f6a4ba7b7bcbeb7d4ea6efc
              region: cn-north-4
```

#### tagRecognition

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:triggerRoute")
  .setProperty(ImageRecognitionProperties.IMAGE_CONTENT, constant("/9j/4AAQSkZJRgABAQEASABIAAD/..."))
  .setProperty(ImageRecognitionProperties.THRESHOLD, constant(60))
  .setProperty(ImageRecognitionProperties.TAG_LANGUAGE, constant("en"))
  .setProperty(ImageRecognitionProperties.TAG_LIMIT, constant(50))
  .to("hwcloud-imagerecognition:tagRecognition?accessKey=*********&secretKey=********&projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4")
```

```xml
<route>
  <from uri="direct:triggerRoute"/>
  <setProperty name="CamelHwCloudImageContent">
    <constant>/9j/4AAQSkZJRgABAQEASABIAAD/...</constant>
  </setProperty>
  <setProperty name="CamelHwCloudImageThreshold">
    <constant>60</constant>
  </setProperty>
  <setProperty name="CamelHwCloudImageTagLanguage">
    <constant>en</constant>
  </setProperty>
  <setProperty name="CamelHwCloudImageTagLimit">
    <constant>50</constant>
  </setProperty>
  <to uri="hwcloud-imagerecognition:tagRecognition?accessKey=*********&amp;secretKey=********&amp;projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&amp;region=cn-north-4"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:triggerRoute
      steps:
        - setProperty:
            name: CamelHwCloudImageContent
            expression:
              constant:
                expression: "/9j/4AAQSkZJRgABAQEASABIAAD/..."
        - setProperty:
            name: CamelHwCloudImageThreshold
            expression:
              constant:
                expression: "60"
        - setProperty:
            name: CamelHwCloudImageTagLanguage
            expression:
              constant:
                expression: en
        - setProperty:
            name: CamelHwCloudImageTagLimit
            expression:
              constant:
                expression: "50"
        - to:
            uri: hwcloud-imagerecognition:tagRecognition
            parameters:
              accessKey: "*********"
              secretKey: "********"
              projectId: 9071a38e7f6a4ba7b7bcbeb7d4ea6efc
              region: cn-north-4
```