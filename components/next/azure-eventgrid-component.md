# Azure Event Grid

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Tell other systems that something has happened, with events for a topic of Azure Event Grid.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-eventgrid.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`tokenCredential`](#_endpoint_query_option_tokenCredential), [`azureKeyCredential`](#_endpoint_query_option_azureKeyCredential)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure event-grid` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-eventgrid</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-eventgrid-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-eventgrid` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

This route sends an event for each new order:

**Java**

```java
from("direct:order")
    .setHeader("CamelAzureEventGridEventType", constant("Shop.OrderCreated"))
    .setHeader("CamelAzureEventGridSubject", simple("orders/${header.orderId}"))
    .to("azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelAzureEventGridEventType">
    <constant>Shop.OrderCreated</constant>
  </setHeader>
  <setHeader name="CamelAzureEventGridSubject">
    <simple>orders/${header.orderId}</simple>
  </setHeader>
  <to uri="azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelAzureEventGridEventType
            expression:
              constant:
                expression: Shop.OrderCreated
        - setHeader:
            name: CamelAzureEventGridSubject
            expression:
              simple:
                expression: "orders/${header.orderId}"
        - to:
            uri: azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events
```

After the colon, you have the endpoint of your topic. You find it in the portal, and it ends with `/api/events`. The body is the data of the event.

> **Warning**
> The topic must have the schema _CloudEvents v1.0_. You choose this when you create it, and the default is another one.

These headers describe the event. Others use them to choose the events that they want:

  
| Header | What it is | When you do not set it |
| --- | --- | --- |
| `CamelAzureEventGridEventType` | What has happened | `Camel.Event` |
| `CamelAzureEventGridSubject` | What it is about | `/camel/event` |
| `CamelAzureEventGridId` | The ID of the event. It is not used for a `List` | A random UUID |
| `CamelAzureEventGridEventTime` | When it has happened, as an `OffsetDateTime` | Now |

The source of the events is always `/camel`.

## The Body

 
| Your body | The data of the event |
| --- | --- |
| A `Map` or an object | JSON |
| Text with a JSON object or array | The same JSON |
| Other text | A JSON string |
| Bytes, a stream or a file | Binary data, in the field `data_base64` |
| A `List` | One event for each element, all with the same type and subject |
| Nothing | The producer fails |
> **Caution**
> A JSON file counts as binary data. To send it as JSON, turn it into text first:

**Java**

```java
from("file:orders")
    .convertBodyTo(String.class)
    .to("azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <convertBodyTo type="String"/>
  <to uri="azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: azure-eventgrid:https://shop.westeurope-1.eventgrid.azure.net/api/events
```

## Get Events

This component only sends. To get events, let Event Grid deliver them to a place that Camel can read. You set this up with an _event subscription_ in Azure:

 
| Deliver to | Read it with |
| --- | --- |
| A queue | [Storage Queue](azure-storage-queue-component.md) or [Service Bus](azure-servicebus-component.md) |
| An event hub | [Event Hubs](azure-eventhubs-component.md) |

This is also how you hear about new files in [Blob Storage](azure-storage-blob-component.md).

## Login

Tell Camel to log in the same way as the Azure command line:

```properties
camel.component.azure-eventgrid.credential-type = AZURE_IDENTITY
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. Your user or the identity needs the role _EventGrid Data Sender_. The role _Owner_ is not enough.

Without this line, Camel wants the key of the topic, in the option `accessKey`. With this line, it does not use the key.

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure event-grid
```

The command prints the values that you need: the `topicEndpoint` for your endpoint, and the `topicAccessKey` for the login:

```properties
camel.component.azure-eventgrid.access-key = THE-TOPIC-ACCESS-KEY
```

The server has its own certificate for HTTPS, and Java must trust it. Use the `trustStore` and the `trustStorePassword` that the command prints:

```bash
export JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=THE-TRUST-STORE -Djavax.net.ssl.trustStorePassword=THE-PASSWORD"
camel run events.camel.yaml
```

Run your route once without this line first. Otherwise, Camel cannot download what it needs, as Java then trusts only this server.

## Your Own Client

When there is exactly one `EventGridPublisherClient` in the registry, Camel uses it, and sends all events to the topic that it was made for. See [Your Own Client](azure-summary.md#_your_own_client) on the Azure page.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Event Grid endpoint is configured using URI syntax:

```
azure-eventgrid:topicEndpoint
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topicEndpoint** (producer) | **Required** The endpoint URL of the Event Grid topic that the producer publishes the events to, for example [https://mytopic.westeurope-1.eventgrid.azure.net/api/events](https://mytopic.westeurope-1.eventgrid.azure.net/api/events). The topic must accept the CloudEvents 1.0 schema. Not used when the publisherClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **publisherClient** (producer) | **Autowired** To use a custom com.azure.messaging.eventgrid.EventGridPublisherClient for CloudEvents. When it is set or autowired, the topicEndpoint and the credential options are not used. |  | EventGridPublisherClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **accessKey** (security) | The access key of the Event Grid topic, for credentialType ACCESS\_KEY. The azureKeyCredential option replaces it, and it is not used when the tokenCredential option is set. |  | String |
| **azureKeyCredential** (security) | **Autowired** The access key of the Event Grid topic as a com.azure.core.credential.AzureKeyCredential, for credentialType ACCESS\_KEY. It replaces the accessKey option, and it is not used when the tokenCredential option is set. |  | AzureKeyCredential |
| **credentialType** (security) | 
How the producer authenticates: ACCESS\_KEY with the azureKeyCredential or accessKey option, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential of the Azure Identity library (the tokenCredential option when it is set, otherwise a new one). With tokenCredential set and this option left at ACCESS\_KEY, Camel uses AZURE\_IDENTITY for a DefaultAzureCredential and TOKEN\_CREDENTIAL for any other credential. With only accessKey or azureKeyCredential set, Camel uses ACCESS\_KEY, unless this option is set to AZURE\_IDENTITY or TOKEN\_CREDENTIAL: then the access key is not used.

Enum values:

-   ACCESS\_KEY
    
-   AZURE\_IDENTITY
    
-   TOKEN\_CREDENTIAL
    





 | ACCESS\_KEY | CredentialType |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential that authenticates the producer with Microsoft Entra ID, such as a DefaultAzureCredential built with a managed identity client id or a tenant id; this instance is used as it is, also with credentialType AZURE\_IDENTITY. When it is set, the accessKey and azureKeyCredential options are not used. |  | TokenCredential |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-eventgrid.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | EventGridConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **publisherClient** (producer) | **Autowired** To use a custom com.azure.messaging.eventgrid.EventGridPublisherClient for CloudEvents. When it is set or autowired, the topicEndpoint and the credential options are not used. |  | EventGridPublisherClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **accessKey** (security) | The access key of the Event Grid topic, for credentialType ACCESS\_KEY. The azureKeyCredential option replaces it, and it is not used when the tokenCredential option is set. |  | String |
| **azureKeyCredential** (security) | **Autowired** The access key of the Event Grid topic as a com.azure.core.credential.AzureKeyCredential, for credentialType ACCESS\_KEY. It replaces the accessKey option, and it is not used when the tokenCredential option is set. |  | AzureKeyCredential |
| **credentialType** (security) | 
How the producer authenticates: ACCESS\_KEY with the azureKeyCredential or accessKey option, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential of the Azure Identity library (the tokenCredential option when it is set, otherwise a new one). With tokenCredential set and this option left at ACCESS\_KEY, Camel uses AZURE\_IDENTITY for a DefaultAzureCredential and TOKEN\_CREDENTIAL for any other credential. With only accessKey or azureKeyCredential set, Camel uses ACCESS\_KEY, unless this option is set to AZURE\_IDENTITY or TOKEN\_CREDENTIAL: then the access key is not used.

Enum values:

-   ACCESS\_KEY
    
-   AZURE\_IDENTITY
    
-   TOKEN\_CREDENTIAL
    





 | ACCESS\_KEY | CredentialType |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential that authenticates the producer with Microsoft Entra ID, such as a DefaultAzureCredential built with a managed identity client id or a tenant id; this instance is used as it is, also with credentialType AZURE\_IDENTITY. When it is set, the accessKey and azureKeyCredential options are not used. |  | TokenCredential |

## Message Headers

The Azure Event Grid component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureEventGridEventType** (producer) Constant: [`EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventgrid/latest/org/apache/camel/component/azure/eventgrid/EventGridConstants.html#EVENT_TYPE) | The type of the event, the type attribute of the CloudEvent. If not set, the producer uses Camel.Event. |  | String |
| **CamelAzureEventGridSubject** (producer) Constant: [`SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventgrid/latest/org/apache/camel/component/azure/eventgrid/EventGridConstants.html#SUBJECT) | The subject of the event, the subject attribute of the CloudEvent. If not set, the producer uses /camel/event. |  | String |
| **CamelAzureEventGridEventTime** (producer) Constant: [`EVENT_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventgrid/latest/org/apache/camel/component/azure/eventgrid/EventGridConstants.html#EVENT_TIME) | The time when the event happened, the time attribute of the CloudEvent. If not set, the producer uses the current time. |  | OffsetDateTime |
| **CamelAzureEventGridId** (producer) Constant: [`ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventgrid/latest/org/apache/camel/component/azure/eventgrid/EventGridConstants.html#ID) | The ID of the event, the id attribute of the CloudEvent, for a body that is a single event. If not set, the producer uses a random UUID. It is not used for a List body: each event of the List gets its own random UUID, as the id of a CloudEvent must be unique for its source. |  | String |

## Message Body

The message body at each side of the Azure Event Grid component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map`, `pojo`, `value`, `text`, `bytes`, `stream`, `file` or `list` | The data of the event: a Map or a POJO is serialized to JSON by the Azure SDK, and a number becomes a JSON number. Text that is a JSON object or array is sent as it is, and other text as a JSON string. Bytes, a stream or a file are sent as binary data (data\_base64): convert JSON in bytes or a stream to a String to send it as JSON. A List is sent as one event per element, and no body fails. |
| **Producer output** | `unchanged` | Unchanged: publishing gives no result, and no header is set. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).