# Azure Event Grid

**Since Camel 4.17**

**Only producer is supported**

The Azure Event Grid component provides the capability to publish events to [Azure Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/overview) topics using [CloudEvents](https://learn.microsoft.com/en-us/azure/event-grid/cloud-event-schema).

Azure Event Grid is an eventing service for the cloud that enables event-driven architectures. It provides event routing from any source to any destination with rich filtering capabilities.

**Prerequisites**

You must have a valid Microsoft Azure account and an Event Grid topic. More information is available at the [Azure Event Grid documentation](https://learn.microsoft.com/en-us/azure/event-grid/).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-eventgrid</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI Format

```text
azure-eventgrid:topicEndpoint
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

The Azure Event Grid component supports the following options which are listed below.

   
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

## Endpoint Options

The Azure Event Grid endpoint is configured using URI syntax:

azure-eventgrid:topicEndpoint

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

## Authentication

The component supports the following credential types via the `credentialType` option:

ACCESS\_KEY

Uses the Event Grid topic access key for authentication (default). Set the `accessKey` option with your topic key.

TOKEN\_CREDENTIAL

Uses a `TokenCredential` implementation (e.g., Azure Identity `DefaultAzureCredential`). Set the `tokenCredential` option.

AZURE\_IDENTITY

Uses Azure Identity default credential chain automatically.

An explicit `credentialType` of `AZURE_IDENTITY` or `TOKEN_CREDENTIAL` is kept when the `accessKey` or `azureKeyCredential` option is also set: the access key is then not used.

## Usage

### Sending events

The producer publishes events as CloudEvents to the configured Event Grid topic endpoint:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("azure-eventgrid:https://my-topic.eastus-1.eventgrid.azure.net/api/events?accessKey=RAW(myKey)");
```

```xml
<route>
    <from uri="direct:start"/>
    <to uri="azure-eventgrid:https://my-topic.eastus-1.eventgrid.azure.net/api/events?accessKey=RAW(myKey)"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: azure-eventgrid:https://my-topic.eastus-1.eventgrid.azure.net/api/events
            parameters:
              accessKey: "RAW(myKey)"
```

### The data of the event

The message body is the data of the CloudEvent:

-   A `Map` or a POJO is serialized to JSON by the Azure SDK, and a number becomes a JSON number.
    
-   Text that is a JSON object or array is sent as it is, and other text as a JSON string.
    
-   Bytes, a stream or a file (also the file of a file consumer) are sent as binary data, in the `data_base64` field of the CloudEvent. To send JSON held in bytes or a stream as JSON, convert it to a `String` first, for example with `convertBodyTo(String.class)`.
    
-   A `List` is sent as one event per element.
    

A message without a body fails. The source of the events is `/camel`. The `CamelAzureEventGridEventType`, `CamelAzureEventGridSubject`, `CamelAzureEventGridId` and `CamelAzureEventGridEventTime` headers set the type, the subject, the id and the time of the events; without them the type is `Camel.Event`, the subject `/camel/event`, the id a random UUID and the time the current time. The `CamelAzureEventGridId` header is only used for a single event: each event of a `List` gets its own random UUID, as the id of a CloudEvent must be unique for its source.