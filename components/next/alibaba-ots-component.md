# Alibaba Tablestore (OTS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Alibaba Cloud Tablestore (OTS) component allows you to perform row operations against a Tablestore instance using the native Tablestore SDK.

-   **Category**: Cloud, Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/alibaba-ots.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`serviceKeys`](#_endpoint_query_option_serviceKeys)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-alibaba-ots</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-alibaba-ots-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-alibaba-ots` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```none
alibaba-ots:operation[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Usage

### Operations

The component supports the following operations:

-   `putRow` - insert a row (producer)
    
-   `getRow` - read a row (producer)
    
-   `updateRow` - update a row (producer)
    
-   `deleteRow` - delete a row (producer)
    
-   `listTables` - list tables in the instance (producer)
    

For row operations, the exchange body must be the corresponding Tablestore SDK request type (`PutRowRequest`, `GetRowRequest`, `UpdateRowRequest`, or `DeleteRowRequest`). The `listTables` operation does not require a message body.

A row operation sets the body to a `Map` of the response, with any returned row under the `row` key. A `BINARY` value of a primary key column or an attribute column is a `byte[]`. A value of another type is a `String`, such as `42` for an `INTEGER` value.

### Producer example

```java
from("direct:start")
    .process(exchange -> {
        PutRowRequest request = new PutRowRequest(new RowPutChange("my-table", primaryKey));
        exchange.getMessage().setBody(request);
    })
    .to("alibaba-ots:putRow?endpoint=https://my-instance.cn-hangzhou.ots.aliyuncs.com&instanceName=my-instance&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

The `listTables` operation needs no message body, so it needs no Java code. In YAML:

```yaml
- route:
    from:
      uri: direct:tables
      steps:
        - to:
            uri: alibaba-ots:listTables
            parameters:
              endpoint: https://my-instance.cn-hangzhou.ots.aliyuncs.com
              instanceName: my-instance
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
        - log:
            message: "Tables: ${body}"
```

## Examples

For more examples, see the unit tests in the `camel-alibaba-ots` module.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Alibaba Tablestore (OTS) endpoint is configured using URI syntax:

```
alibaba-ots:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAlibabaOtsOperation header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option.

Enum values:

-   putRow
    
-   getRow
    
-   updateRow
    
-   deleteRow
    
-   listTables
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpoint** (producer) | **Required** The endpoint of the Tablestore instance, which starts with http:// or https://, for example [https://my-instance.cn-hangzhou.ots.aliyuncs.com](https://my-instance.cn-hangzhou.ots.aliyuncs.com). Not used when the otsClient option is set or autowired. |  | String |
| **instanceName** (producer) | **Required** The name of the Tablestore instance. Not used when the otsClient option is set or autowired. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **otsClient** (advanced) | **Autowired** To use a custom com.alicloud.openservices.tablestore.SyncClient. The producer sends its requests with this client, and the endpoint, instanceName, accessKey, secretKey and serviceKeys options are not used. The Camel endpoint does not shut down a client that is set or autowired. If no client is set or autowired, the Camel endpoint creates a SyncClient from these options. It creates this client when the producer processes its first message, and shuts it down when the Camel endpoint stops. |  | SyncClient |
| **accessKey** (security) | The AccessKey ID of the AccessKey pair for the requests that the producer sends to Tablestore. If not set, the accessKey of the serviceKeys option is used, and one of the two is required. Not used when the otsClient option is set or autowired. |  | String |
| **secretKey** (security) | The AccessKey secret of the AccessKey pair for the requests that the producer sends to Tablestore. If not set, the secretKey of the serviceKeys option is used, and one of the two is required. Not used when the otsClient option is set or autowired. |  | String |
| **serviceKeys** (security) | The AccessKey pair as an org.apache.camel.component.alibaba.common.models.ServiceKeys. Its accessKey is the AccessKey ID and its secretKey is the AccessKey secret. Each of the two is used when the option of the same name is not set. Not used when the otsClient option is set or autowired. |  | ServiceKeys |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.alibaba-ots.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Alibaba Tablestore (OTS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAlibabaOtsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-ots/latest/org/apache/camel/component/alibaba/ots/constants/AlibabaOtsHeaders.html#OPERATION) | 
The operation that the producer performs. This header replaces the operation option. If this header is not set, an exchange property of the same name replaces the operation option.

Enum values:

-   putRow
    
-   getRow
    
-   updateRow
    
-   deleteRow
    
-   listTables
    





 |  | String |
| **CamelAlibabaOtsRequestId** (producer) Constant: [`REQUEST_ID`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-ots/latest/org/apache/camel/component/alibaba/ots/constants/AlibabaOtsHeaders.html#REQUEST_ID) | The request ID that Tablestore returns in the response to the operation. The producer removes it before a request, and sets it from the response. |  | String |

## Message Body

The message body at each side of the Alibaba Tablestore (OTS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The request of the Tablestore SDK for the row operations, such as a PutRowRequest for putRow: any other body fails. listTables does not read the body.

-   With `operation=putRow`: `pojo` (`com.alicloud.openservices.tablestore.model.PutRowRequest`)
    
-   With `operation=getRow`: `pojo` (`com.alicloud.openservices.tablestore.model.GetRowRequest`)
    
-   With `operation=updateRow`: `pojo` (`com.alicloud.openservices.tablestore.model.UpdateRowRequest`)
    
-   With `operation=deleteRow`: `pojo` (`com.alicloud.openservices.tablestore.model.DeleteRowRequest`)
    





 |
| **Producer output** | `map` | 

A Map of the response for the row operations: the requestId, the consumedCapacity and any row as a Map. A BINARY value of its primaryKey and columns is a byte\[\], and a value of another type is a String. listTables gives a List of the table names.

-   With `operation=listTables`: `list` (`java.util.List<String>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).