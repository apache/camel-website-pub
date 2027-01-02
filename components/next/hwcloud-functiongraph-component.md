# Huawei FunctionGraph

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Huawei Cloud FunctionGraph component allows you to integrate with [FunctionGraph](https://www.huaweicloud.com/intl/en-us/product/functiongraph.html) provided by Huawei Cloud.

-   **Category**: Cloud, Serverless
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/huaweicloud-functiongraph.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`serviceKeys`](#_endpoint_query_option_serviceKeys), [`proxyPassword`](#_endpoint_query_option_proxyPassword), [`proxyUser`](#_endpoint_query_option_proxyUser)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-huaweicloud-functiongraph</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-huaweicloud-functiongraph-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-huaweicloud-functiongraph` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
hwcloud-functiongraph:operation[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (16) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Usage

### Message properties evaluated by the FunctionGraph producer

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelHwCloudFgOperation` | `String` | Name of operation to invoke |
| `CamelHwCloudFgFunction` | `String` | Name of function to invoke operation on |
| `CamelHwCloudFgPackage` | `String` | Name of the function package |
| `CamelHwCloudFgXCffLogType` | `String` | Type of log to be returned by FunctionGraph operation |

If the operation, function name, or function package are set, they will override their corresponding query parameter.

### Message properties set by the FunctionGraph producer

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelHwCloudFgXCffLogs` | `String` | Unique log returned by FunctionGraph after processing the request if `CamelHwCloudFgXCffLogType` is set |

### List of Supported FunctionGraph Operations

-   invokeFunction - to invoke a serverless function
    

### Message body

The body of the message is the event of the function, which FunctionGraph takes as a JSON object. It can be a `Map`, or a JSON object as a `String`, bytes, a stream or a file. A JSON array or another JSON value that is not an object fails with an `IllegalArgumentException`: wrap it in a JSON object, such as `{"items": [1, 2, 3]}`. Marshal a POJO to JSON first.

After the call, the body of the message is the result of the function as text:

-   When the result is a JSON object with a top-level `body` field, such as the result of a function behind an API Gateway trigger (`{"statusCode": 200, "headers": {...}, "body": "..."}`), the body is that field: a string as it is, an object or an array as JSON. The body is null when the field is null.
    
-   Otherwise, the body is the whole result as it is, such as a JSON object without a `body` field, a JSON array or plain text.
    

### Using ServiceKey Configuration Bean

Access key and secret keys are required to authenticate against cloud FunctionGraph service. You can avoid having them being exposed and scattered over in your endpoint uri by wrapping them inside a bean of class `org.apache.camel.component.huaweicloud.common.models.ServiceKeys`. Add it to the registry and let Camel look it up by referring the object via endpoint query parameter `serviceKeys`.

Check the following code snippets:

```xml
<bean name="myServiceKeyConfig" type="org.apache.camel.component.huaweicloud.common.models.ServiceKeys">
  <properties>
    <property key="accessKey" value="your_access_key"/>
    <property key="secretKey" value="your_secret_key"/>
  </properties>
</bean>
```

**Java**

```java
from("direct:triggerRoute")
 .setProperty("CamelHwCloudFgOperation", constant("invokeFunction"))
 .setProperty("CamelHwCloudFgFunction", constant("your_function_name"))
 .setProperty("CamelHwCloudFgPackage", constant("your_function_package"))
 .to("hwcloud-functiongraph:invokeFunction?projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&region=cn-north-4&serviceKeys=#myServiceKeyConfig")
```

**XML**

```xml
<route>
  <from uri="direct:triggerRoute"/>
  <setProperty name="CamelHwCloudFgOperation">
    <constant>invokeFunction</constant>
  </setProperty>
  <setProperty name="CamelHwCloudFgFunction">
    <constant>your_function_name</constant>
  </setProperty>
  <setProperty name="CamelHwCloudFgPackage">
    <constant>your_function_package</constant>
  </setProperty>
  <to uri="hwcloud-functiongraph:invokeFunction?projectId=9071a38e7f6a4ba7b7bcbeb7d4ea6efc&amp;region=cn-north-4&amp;serviceKeys=#myServiceKeyConfig"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:triggerRoute
      steps:
        - setProperty:
            name: CamelHwCloudFgOperation
            expression:
              constant:
                expression: invokeFunction
        - setProperty:
            name: CamelHwCloudFgFunction
            expression:
              constant:
                expression: your_function_name
        - setProperty:
            name: CamelHwCloudFgPackage
            expression:
              constant:
                expression: your_function_package
        - to:
            uri: hwcloud-functiongraph:invokeFunction
            parameters:
              projectId: 9071a38e7f6a4ba7b7bcbeb7d4ea6efc
              region: cn-north-4
              serviceKeys: "#myServiceKeyConfig"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Huawei FunctionGraph endpoint is configured using URI syntax:

```
hwcloud-functiongraph:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | **Required** The operation that the producer performs. Only invokeFunction is supported. The CamelHwCloudFgOperation exchange property replaces this option. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpoint** (producer) | The endpoint URL of FunctionGraph, for example [https://functiongraph.cn-north-4.myhuaweicloud.com](https://functiongraph.cn-north-4.myhuaweicloud.com). When set, the client uses it instead of the endpoint of the region option. The region option is still needed for the URN of the function. |  | String |
| **functionName** (producer) | The name of the function to invoke. The producer always invokes the latest version of the function. The CamelHwCloudFgFunction exchange property replaces this option, and one of them must be set. |  | String |
| **functionPackage** (producer) | The package of the function, which is part of the URN of the function. The CamelHwCloudFgPackage exchange property replaces this option. | default | String |
| **projectId** (producer) | **Required** The ID of the Huawei Cloud project of the function. The producer uses it in the URN of the function and in the credentials of the requests. |  | String |
| **region** (producer) | **Required** The region ID of FunctionGraph, for example cn-north-4. The producer uses it in the URN of the function, and to build the client when the endpoint option is not set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **functionGraphClient** (advanced) | An existing FunctionGraphClient for the producer to use, usually a reference to a bean in the registry. When it is set, the producer does not create a client, so the endpoint, proxy and ignoreSslVerification options do not configure one. The region and projectId options are still needed for the URN of the function, and accessKey and secretKey, or serviceKeys, must still be set. |  | FunctionGraphClient |
| **proxyHost** (proxy) | The host name or IP address of the proxy server. The producer uses a proxy only when both this option and the proxyPort option are set. |  | String |
| **proxyPassword** (proxy) | The password to authenticate with the proxy server. It is used only when the proxyUser option is set. |  | String |
| **proxyPort** (proxy) | The port of the proxy server. The producer uses a proxy only when both this option and the proxyHost option are set. |  | int |
| **proxyUser** (proxy) | The user name to authenticate with the proxy server. It is used only when the proxyHost and proxyPort options are set. |  | String |
| **accessKey** (security) | The access key ID (AK) of the Huawei Cloud credentials. It is not used when the serviceKeys option is set. |  | String |
| **ignoreSslVerification** (security) | Whether to skip the verification of the TLS certificate of the server. This makes the connection insecure: use it only for testing. | false | boolean |
| **secretKey** (security) | The secret access key (SK) of the Huawei Cloud credentials. It is not used when the serviceKeys option is set. |  | String |
| **serviceKeys** (security) | The AK/SK pair as an org.apache.camel.component.huaweicloud.common.models.ServiceKeys. When set, its accessKey and secretKey replace the accessKey and secretKey options. |  | ServiceKeys |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hwcloud-functiongraph.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Huawei FunctionGraph component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map`, `text`, `bytes`, `stream` or `file` | The event of the function, which FunctionGraph takes as a JSON object: a Map, or a JSON object as text, bytes, a stream or a file. A JSON array or another JSON value fails: wrap it in a JSON object. A POJO fails unless its text is JSON: marshal it to JSON first. No body fails. |
| **Producer output** | `text` or `null` | The result of the function as text. When the result is a JSON object with a top-level body field, such as the result of a function behind an API Gateway trigger, the body field: a string as it is, an object or an array as JSON, and no body when the field is null. Otherwise the whole result as it is. No body when the function gives no result. With the CamelHwCloudFgXCffLogType exchange property set, the log of the call is in the CamelHwCloudFgXCffLogs exchange property. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).