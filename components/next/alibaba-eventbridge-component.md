# Alibaba EventBridge

**Since Camel 4.23**

**Only producer is supported**

The Alibaba Cloud EventBridge component allows you to publish CloudEvents to an EventBridge event bus.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-alibaba-eventbridge</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

```none
alibaba-eventbridge:operation[?options]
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

The Alibaba EventBridge component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Endpoint Options

The Alibaba EventBridge endpoint is configured using URI syntax:

alibaba-eventbridge:operation

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs. The CamelAlibabaEventBridgeOperation header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option.

Enum values:

-   putEvents
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowedEventSources** (producer) | The event sources and event types that the producer allows on each event bus. Written as JSON or as bus blocks in the form bus1\[source1 = type1,type2\] | bus2\[source2 = type3\]. Semicolons separate the event sources of one event bus. A value in the form source1 = type1,type2 applies to the event bus that eventBusName sets for the exchange. If eventBusName is not set, it applies to every event bus. The CamelAlibabaEventBridgeAllowedEventSources header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. If none of the three is set, the producer allows every event bus, event source and event type. |  | String |
| **endpoint** (producer) | **Required** The endpoint of EventBridge, which is a host name without http:// or https://. The region option does not determine the endpoint, so this option is required. Not used when the eventBridgeClient option is set or autowired. |  | String |
| **eventBusName** (producer) | The name of the event bus for a JSON text or Map body. The CamelAlibabaEventBridgeEventBusName header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. The key eventBusName of a Map body replaces the three. One of the three is required for a JSON text body, or a Map body without that key. |  | String |
| **eventSource** (producer) | The event source for a JSON text or Map body. The value must be a URI. The CamelAlibabaEventBridgeEventSource header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. The key eventSource or source of a Map body replaces the three. One of the three is required for a JSON text body, or a Map body without that key. |  | String |
| **eventSubject** (producer) | The event subject for a JSON text or Map body. The CamelAlibabaEventBridgeEventSubject header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. The key eventSubject or subject of a Map body replaces the three. If neither the three nor that key is set, the producer adds no event subject to the event. |  | String |
| **eventType** (producer) | The event type for a JSON text or Map body. The CamelAlibabaEventBridgeEventType header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. The key eventType or type of a Map body replaces the three. One of the three is required for a JSON text body, or a Map body without that key. |  | String |
| **region** (producer) | The region ID of EventBridge, for example cn-hangzhou. The producer sends it in the HTTP header x-eventbridge-regionId of each request. Not used when the eventBridgeClient option is set or autowired. |  | String |
| **validateEventSource** (producer) | Whether to check that the event bus exists and has a rule that matches the event source. The producer calls listEventBuses and listRules to check this. The producer also checks that each event source that allowedEventSources lists for the event bus matches a rule. The CamelAlibabaEventBridgeValidateEventSource header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. | false | boolean |
| **validateEventSpec** (producer) | Whether to check the keys specversion and id of a Map body. The value of specversion must be 1.0, and the value of id must not be blank. The CamelAlibabaEventBridgeValidateEventSpec header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. | true | boolean |
| **validateEventType** (producer) | Whether to check that the event bus exists and has a rule that matches the event source and event type. The producer calls listEventBuses and listRules to check this. The producer also checks that each event type that allowedEventSources lists for the event bus matches a rule. The CamelAlibabaEventBridgeValidateEventType header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. | false | boolean |
| **eventSourceCacheTtl** (producer (advanced)) | The time in milliseconds for which the producer caches the result of listEventBuses and listRules for an event bus. Only used when validateEventSource or validateEventType is true. Use 0 or less to cache nothing. The CamelAlibabaEventBridgeEventSourceCacheTtl header replaces this option for a request that the producer sends. If that header is not set, an exchange property of the same name replaces this option. | 300000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **eventBridgeClient** (advanced) | **Autowired** To use a custom com.aliyun.eventbridge.EventBridgeClient. The producer sends requests with this client, and the region, endpoint, tls, accessKey, secretKey and serviceKeys options are not used. If no client is set or autowired, the Camel endpoint creates an EventBridgeClient from these options. It creates this client when the producer processes its first message. |  | EventBridgeClient |
| **accessKey** (security) | The AccessKey ID of the AccessKey pair for the requests that the producer sends to EventBridge. If not set, the accessKey of the serviceKeys option is used, and one of the two is required. Not used when the eventBridgeClient option is set or autowired. |  | String |
| **secretKey** (security) | The AccessKey secret of the AccessKey pair for the requests that the producer sends to EventBridge. If not set, the secretKey of the serviceKeys option is used, and one of the two is required. Not used when the eventBridgeClient option is set or autowired. |  | String |
| **serviceKeys** (security) | The AccessKey pair as an org.apache.camel.component.alibaba.common.models.ServiceKeys. Its accessKey is the AccessKey ID and its secretKey is the AccessKey secret. Each of the two is used when the option of the same name is not set. Not used when the eventBridgeClient option is set or autowired. |  | ServiceKeys |
| **tls** (security) | Whether the producer sends its requests to EventBridge over HTTPS. If false, it sends them over HTTP. Not used when the eventBridgeClient option is set or autowired. | true | boolean |

## Message Headers

The Alibaba EventBridge component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAlibabaEventBridgeOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#OPERATION) | 
The operation that the producer performs. This header replaces the operation option. If this header is not set, an exchange property of the same name replaces the operation option.

Enum values:

-   putEvents
    





 |  | String |
| **CamelAlibabaEventBridgeEventBusName** (producer) Constant: [`EVENT_BUS_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#EVENT_BUS_NAME) | The name of the event bus for a JSON text or Map body. This header replaces the eventBusName option. If this header is not set, an exchange property of the same name replaces the eventBusName option. The key eventBusName of a Map body replaces this header. |  | String |
| **CamelAlibabaEventBridgeEventSource** (producer) Constant: [`EVENT_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#EVENT_SOURCE) | The event source for a JSON text or Map body. The value must be a URI. This header replaces the eventSource option. If this header is not set, an exchange property of the same name replaces the eventSource option. The key eventSource or source of a Map body replaces this header. |  | String |
| **CamelAlibabaEventBridgeEventType** (producer) Constant: [`EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#EVENT_TYPE) | The event type for a JSON text or Map body. This header replaces the eventType option. If this header is not set, an exchange property of the same name replaces the eventType option. The key eventType or type of a Map body replaces this header. |  | String |
| **CamelAlibabaEventBridgeEventSubject** (producer) Constant: [`EVENT_SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#EVENT_SUBJECT) | The event subject for a JSON text or Map body. This header replaces the eventSubject option. If this header is not set, an exchange property of the same name replaces the eventSubject option. The key eventSubject or subject of a Map body replaces this header. |  | String |
| **CamelAlibabaEventBridgeValidateEventSource** (producer) Constant: [`VALIDATE_EVENT_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#VALIDATE_EVENT_SOURCE) | Whether to check that the event bus exists and has a rule that matches the event source. The producer calls listEventBuses and listRules to check this. The producer also checks that each event source that allowedEventSources lists for the event bus matches a rule. This header replaces the validateEventSource option. If this header is not set, an exchange property of the same name replaces the validateEventSource option. |  | Boolean |
| **CamelAlibabaEventBridgeValidateEventType** (producer) Constant: [`VALIDATE_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#VALIDATE_EVENT_TYPE) | Whether to check that the event bus exists and has a rule that matches the event source and event type. The producer calls listEventBuses and listRules to check this. The producer also checks that each event type that allowedEventSources lists for the event bus matches a rule. This header replaces the validateEventType option. If this header is not set, an exchange property of the same name replaces the validateEventType option. |  | Boolean |
| **CamelAlibabaEventBridgeValidateEventSpec** (producer) Constant: [`VALIDATE_EVENT_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#VALIDATE_EVENT_SPEC) | Whether to check the keys specversion and id of a Map body. The value of specversion must be 1.0, and the value of id must not be blank. This header replaces the validateEventSpec option. If this header is not set, an exchange property of the same name replaces the validateEventSpec option. |  | Boolean |
| **CamelAlibabaEventBridgeAllowedEventSources** (producer) Constant: [`ALLOWED_EVENT_SOURCES`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#ALLOWED_EVENT_SOURCES) | The event sources and event types that the producer allows on each event bus. The value must be a Map, a Collection or a String as in the allowedEventSources option. This header replaces the allowedEventSources option. If this header is not set, an exchange property of the same name replaces the allowedEventSources option. |  | Object |
| **CamelAlibabaEventBridgeEventSourceCacheTtl** (producer) Constant: [`EVENT_SOURCE_CACHE_TTL`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#EVENT_SOURCE_CACHE_TTL) | The time in milliseconds for which the producer caches the result of listEventBuses and listRules for an event bus. Only used when validateEventSource or validateEventType is true. Use 0 or less to cache nothing. This header replaces the eventSourceCacheTtl option. If this header is not set, an exchange property of the same name replaces the eventSourceCacheTtl option. |  | Long |
| **CamelAlibabaEventBridgeRequestId** (producer) Constant: [`REQUEST_ID`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-eventbridge/latest/org/apache/camel/component/alibaba/eventbridge/constants/AlibabaEventBridgeHeaders.html#REQUEST_ID) | The request ID that EventBridge returns in the response to the operation. The producer removes it before a request, and sets it from the response. |  | String |

## Message Body

The message body at each side of the Alibaba EventBridge component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | The event to publish: the JSON text of the data of the event, as text, or as bytes, a stream, a file or a POJO that converts to bytes, such as a ByteBuffer, read in the charset of the exchange (UTF-8 by default), with the source, the type and the bus from the options, headers or exchange properties; a Map of the event fields, such as eventSource, eventType and eventData, where a Map or a POJO as data is serialized to JSON with Gson, so pass a Jackson JsonNode as its JSON text; a CloudEvent of the Alibaba SDK; or a List of these for a batch. Another collection, an array other than a byte\[\], a POJO that does not convert to bytes, or no body fails. |
| **Producer output** | `map` (`java.util.Map`) | A Map with the requestId, the failedEntryCount, the resourceOwnerAccountId and the entryList of the response, with the request id in the CamelAlibabaEventBridgeRequestId header too. An event that EventBridge rejects does not fail the exchange: check failedEntryCount. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### HTTPS

The client that the Camel endpoint creates sends its requests over HTTPS by default. To use HTTP instead, set `tls=false`.

A client set or autowired in the `eventBridgeClient` option keeps its own protocol. If its `Config` sets no protocol, that client uses HTTP.

### Message Headers and Properties

The component defines constants in package `org.apache.camel.component.alibaba.eventbridge.constants`:

-   `AlibabaEventBridgeHeaders` defines all message header constants evaluated or set by the EventBridge producer.
    
-   `AlibabaEventBridgeProperties` extends `AlibabaEventBridgeHeaders` and inherits all its constants, for use as Exchange property names (such as `OPERATION`).
    

#### Message headers evaluated by the EventBridge producer

   
| Constant (`AlibabaEventBridgeHeaders`) | Header String | Type | Description |
| --- | --- | --- | --- |
| `OPERATION` | `CamelAlibabaEventBridgeOperation` | `String` | Name of operation to invoke, such as `putEvents` (overrides the endpoint option). |
| `EVENT_BUS_NAME` | `CamelAlibabaEventBridgeEventBusName` | `String` | Event bus name to publish events to (overrides the endpoint option). |
| `EVENT_SOURCE` | `CamelAlibabaEventBridgeEventSource` | `String` | Event source URI (overrides the endpoint option). |
| `EVENT_TYPE` | `CamelAlibabaEventBridgeEventType` | `String` | Event type (overrides the endpoint option). |
| `EVENT_SUBJECT` | `CamelAlibabaEventBridgeEventSubject` | `String` | Event subject (overrides the endpoint option). |
| `VALIDATE_EVENT_SOURCE` | `CamelAlibabaEventBridgeValidateEventSource` | `boolean` | Whether to validate the event bus and event source against Alibaba Cloud. |
| `VALIDATE_EVENT_TYPE` | `CamelAlibabaEventBridgeValidateEventType` | `boolean` | Whether to validate the event type against Alibaba Cloud rule filter patterns for that source. |
| `VALIDATE_EVENT_SPEC` | `CamelAlibabaEventBridgeValidateEventSpec` | `boolean` | Whether to check the keys `specversion` and `id` of a `Map` body. The value of `specversion` must be `1.0`, and the value of `id` must not be blank. |
| `ALLOWED_EVENT_SOURCES` | `CamelAlibabaEventBridgeAllowedEventSources` | `Object` | Allowed event sources and source-scoped event types per bus (DSL string, JSON string, Map, or List). |
| `EVENT_SOURCE_CACHE_TTL` | `CamelAlibabaEventBridgeEventSourceCacheTtl` | `long` | Cache time-to-live in milliseconds for the Alibaba Cloud event bus and its enabled rules (defaults to `300000` / 5 minutes). |

If any of the above headers are set, they will override their corresponding exchange property or endpoint option.

#### Message headers set by the EventBridge producer

   
| Constant (`AlibabaEventBridgeHeaders`) | Header String | Type | Description |
| --- | --- | --- | --- |
| `REQUEST_ID` | `CamelAlibabaEventBridgeRequestId` | `String` | Alibaba Cloud request ID returned by EventBridge. |

#### Exchange properties

   
| Constant (`AlibabaEventBridgeProperties`) | Property String | Type | Description |
| --- | --- | --- | --- |
| `OPERATION` | `CamelAlibabaEventBridgeOperation` | `String` | Name of operation to invoke (e.g. `putEvents`). Inherits all constants from `AlibabaEventBridgeHeaders`. |

### Event payload Map keys evaluated by the producer

When the message body is a `Map` (or `List<Map>` for publishing batch events), the producer validates and converts the Map into CloudEvents. Both Alibaba EventBridge dictionary keys and standard CloudEvents 1.0 specification keys are supported:

   
| Alibaba Key | CloudEvents Key | Type | Description |
| --- | --- | --- | --- |
| `eventBusName` | \- | `String` | Target event bus name (overrides header or endpoint option). |
| `eventSource` | `source` | `String` / `URI` | Event source identifier (e.g., `acs:oss:cn-hangzhou:12345:my-bucket` or `my.custom.service`). |
| `eventType` | `type` | `String` | Event type identifier (e.g., `oss:ObjectCreated:PutObject` or `OrderCreated`). |
| `eventSubject` | `subject` | `String` | Event subject / topic identifier. |
| `eventData` | `data` | `Object` | Event payload data (serialized to JSON string if passed as a Map, POJO, or primitive). The producer sends a `byte[]` as it is. It encodes a text in the charset of the `datacontenttype` key, or in UTF-8 without a charset. |
| \- | `id` | `String` | Unique event identifier (optional; auto-generated UUID if omitted). Cannot be blank if provided. |
| \- | `time` | `String` / `Date` / `Instant` / `Number` | Event timestamp in RFC 3339 / ISO-8601 format (e.g., `2026-08-23T10:15:30Z`), `Date`, `Instant`, or a `Number` of milliseconds since the epoch. |
| \- | `specversion` | `String` | CloudEvents specification version. Must be `1.0` if specified. |
| \- | `datacontenttype` | `String` | Media type of event data (e.g. `application/json`). |
| \- | `dataschema` | `String` / `URI` | URI identifying the schema that data adheres to. |

For a JSON text body, the producer also generates the `id` as a random UUID. The producer generates a new `id` each time it sends the event, so a redelivery sends the event with a different `id`. To send the same `id` on a redelivery, use a `Map` body with the `id` key.

### Event Validation and Caching

The component supports a 3-level hierarchical validation model: `EventBus (N) → EventSources (N specific to that EventBus) → EventTypes (N specific to that EventSource)`

**Cloud Validation with Cache (`validateEventSource` and `validateEventType`):**

-   **Validated Cache Update Workflow**: When validation is enabled, the component queries `listEventBuses` and `listRules` on Alibaba Cloud EventBridge.
    
-   **Fail-Closed Semantics**: If Alibaba Cloud API calls fail (network errors, permission errors, rate limits) or if target buses/rules are missing, validation fails closed immediately and throws an `IllegalArgumentException` to prevent unvalidated events from being published during outages.
    
-   **Event Pattern Rules**: The producer matches the `source` and `type` keys of each enabled rule as the EventBridge page on event patterns describes. It reads exact values and the operators `prefix`, `suffix`, `contains`, `anything-but`, `exists` and `cidr`. An element that the page does not describe never matches, and `*` is a literal character.
    
-   **Cache Population**: The producer caches the bus and its enabled rules for the TTL, and checks each message against them. It checks each source and type of `allowedEventSources`, then the source and type of the event. The TTL is `eventSourceCacheTtl` (300000 by default) or, per message, `CamelAlibabaEventBridgeEventSourceCacheTtl`, and a TTL of 0 or less caches nothing.
    

**Whitelist Validation (`allowedEventSources`):**

-   Statically validates that the event bus, source URI, and event type in outgoing CloudEvents conform to a configured whitelist.
    
-   Restricts publishing to only authorized event sources and event types per event bus.
    
-   Supports single-bus shorthand, multi-bus DSL, JSON string format, and Java objects (`Map` / `List`).
    

### Security Considerations and Untrusted Ingress

> **Important**
> The headers and exchange properties of this component replace the endpoint options of the same name.
>
> When building routes that accept untrusted external ingress (such as HTTP endpoints, webhooks, or public messaging queues), external messages may carry `CamelAlibabaEventBridge*` headers that could override endpoint-level security policies (such as `allowedEventSources` or validation toggles).
>
> To prevent untrusted callers from manipulating security policies, always sanitize or remove Camel headers before forwarding to the Alibaba EventBridge producer:
>
> -   Java
>     
> -   YAML
>     
>
> ```java
> from("platform-http:/ingress")
>     .removeHeaders("CamelAlibabaEventBridge*")
>     .to("alibaba-eventbridge:putEvents?eventBusName=orders-bus&eventSource=app.orders&eventType=order:created:v1&allowedEventSources=RAW(app.orders -> order:created:v1)&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)")
>     .marshal().json();
> ```
>
> ```yaml
> - route:
>     from:
>       uri: platform-http:/ingress
>       steps:
>         - removeHeaders:
>             pattern: CamelAlibabaEventBridge*
>         - to:
>             uri: alibaba-eventbridge:putEvents
>             parameters:
>               eventBusName: orders-bus
>               eventSource: app.orders
>               eventType: order:created:v1
>               allowedEventSources: "RAW(app.orders -> order:created:v1)"
>               region: cn-hangzhou
>               endpoint: 12345.eventbridge.cn-hangzhou.aliyuncs.com
>               accessKey: "{{alibaba.access-key}}"
>               secretKey: "{{alibaba.secret-key}}"
>         - marshal:
>             json: {}
> ```

### Allowed Event Sources Configuration

The `allowedEventSources` option (and the `CamelAlibabaEventBridgeAllowedEventSources` header) allows you to define fine-grained whitelists for event buses, event sources, and source-scoped event types.

 
| Format | Description and Syntax |
| --- | --- |
| **Single-Bus Shorthand DSL** | 
Configures allowed sources and types for the default event bus (or wildcard `*`):

```text
source1 -> type1, type2; source2 -> type3
```

-   Uses `→` or `=` as the mapping operator between source and comma-separated event types.
    
-   Multiple sources are separated with semicolons (`;`).
    
-   If event types are omitted (e.g. `source1; source2 → type3`), any event type is allowed for `source1`.
    
-   Sources containing scheme colons or port numbers (e.g. `[http://example.com:8080/events](http://example.com:8080/events)` or `urn:custom:source`) are supported without conflict because type mapping is performed exclusively via `→` and `=`.
    





 |
| **Multi-Bus DSL** | 

Scopes allowed event sources and event types per specific event bus:

```text
bus1[source1 -> type1, type2; source2 -> type3] | bus2[source3 -> type4]
```

-   Each bus block is designated by `busName[…​]`.
    
-   Multiple bus blocks are separated by pipe (`|`).
    
-   Multiple sources within a bus block are separated with semicolons (`;`).
    
-   The producer dynamically matches each outgoing event’s bus against its corresponding bus block.
    





 |
| **JSON String Configuration** | Defines hierarchical multi-bus or single-bus whitelists via JSON: \* **Multi-bus JSON structure**: Top-level keys are event bus names, mapping to child objects of `source → [types]`. \* **Single-bus JSON structure**: Flat object of `source → [types]` applied to the default bus. \* Types can be specified as a JSON array (`["type1", "type2"]`) or a comma-separated string (`"type1, type2"`). |
| **Java Objects** | 

The `allowedEventSources` option takes text. Java objects work only in the `CamelAlibabaEventBridgeAllowedEventSources` header and exchange property:

-   `Map<String, Map<String, Collection<String>>>` (Bus → Source → Types)
    
-   `Map<String, Collection<String>>` (Source → Types under default bus)
    
-   `List<AllowedEventBus>` or `List<AllowedEventSource>` models.
    





 |

#### Single-Bus Configuration

When your route publishes to a single event bus (specified via `eventBusName` or endpoint URI), you can use the single-bus shorthand DSL or flat JSON format:

**Shorthand DSL syntax:**

```text
acs:oss:cn-hangzhou:12345:my-bucket -> oss:ObjectCreated:PutObject, oss:ObjectCreated:PostObject; app.orders -> order:created:v1
```

In the endpoint URI (using `RAW(…​)` to preserve special characters):

```text
alibaba-eventbridge:putEvents?eventBusName=my-bus&allowedEventSources=RAW(acs:oss:cn-hangzhou:12345:my-bucket -> oss:ObjectCreated:PutObject, oss:ObjectCreated:PostObject; app.orders -> order:created:v1)&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(ak)&secretKey=RAW(sk)
```

#### Multi-Bus Configuration

When your route publishes events or batches spanning multiple distinct event buses, use the multi-bus DSL syntax to isolate permissions per bus:

**Multi-Bus DSL syntax:**

```text
orders-bus[acs:oss:cn-hangzhou:12345:orders -> oss:ObjectCreated:PutObject; app.orders -> order:created:v1] | payments-bus[app.payments -> payment:authorized:v1, payment:captured:v1]
```

**Multi-Bus DSL Grammar and Components:**

-   **Bus Scopes**: Each bus definition is enclosed in square brackets: `busName[…​]`.
    
-   **Bus Separator**: Pipe (`|`) separates multiple bus scope definitions.
    
-   **Source Separator**: Semicolon (`;`) separates multiple sources within a bus scope.
    
-   **Event Type Mapping**: Arrow (`→`) or equals (`=`) maps a source to its allowed comma-separated event types. Sources containing colons (such as URI ports or URNs) are supported without conflict.
    
-   **Wildcard Fallback**: Use `*[…​]` to match any event bus not explicitly named.
    
-   **Omitted Types**: If event types are omitted for a source (e.g. `orders-bus[app.orders]`), any event type is permitted for that source.
    

**In the endpoint URI:**

```text
alibaba-eventbridge:putEvents?allowedEventSources=RAW(orders-bus[acs:oss:cn-hangzhou:12345:orders -> oss:ObjectCreated:PutObject] | payments-bus[app.payments -> payment:captured:v1])&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(ak)&secretKey=RAW(sk)
```

If a message targeted for `orders-bus` attempts to use an event source configured only under `payments-bus`, validation fails with an `IllegalArgumentException`.

#### JSON Configuration

JSON configuration provides a clean, structured representation that is particularly well-suited for Spring Boot `application.yml`, Kubernetes ConfigMaps, or Camel JBang properties.

**Multi-Bus JSON structure:**

```json
{
  "orders-bus": {
    "acs:oss:cn-hangzhou:12345:orders": [
      "oss:ObjectCreated:PutObject",
      "oss:ObjectCreated:PostObject"
    ],
    "app.orders": [
      "order:created:v1",
      "order:cancelled:v1"
    ]
  },
  "payments-bus": {
    "app.payments": [
      "payment:authorized:v1",
      "payment:captured:v1"
    ]
  }
}
```

**Single-Bus flat JSON structure:**

```json
{
  "acs:oss:cn-hangzhou:12345:my-bucket": [
    "oss:ObjectCreated:PutObject",
    "oss:ObjectCreated:PostObject"
  ],
  "app.orders": [
    "order:created:v1"
  ]
}
```

In addition to JSON arrays, comma-separated strings are also supported for event types:

```json
{
  "app.orders": "order:created:v1, order:cancelled:v1"
}
```

### Response metadata in message body

The `putEvents` producer operation returns structured response metadata in the message body (`Map<String, Object>`):

  
| Key | Type | Description |
| --- | --- | --- |
| `requestId` | `String` | Request identifier returned by EventBridge. |
| `resourceOwnerAccountId` | `String` | Resource owner account identifier. |
| `failedEntryCount` | `Integer` | Number of failed entries in the batch. |
| `entryList` | `List<Map>` | List of entry results, where each entry map contains `eventId`, `traceId`, `errorCode`, and `errorMessage`. The producer sets this key only when the response has an entry list. |

### Operations

The component supports the following operations:

-   `putEvents` - publish one or more CloudEvents (producer).
    

## Examples

### Publish event with String / JSON body

The body is the JSON text of the data of the event, and the event source, type and bus come from the options or the headers. The JSON text can also be bytes, a stream or a file, such as the body of an HTTP or Kafka consumer: the producer reads it in the charset of the exchange (the `CamelCharsetName` header or property, UTF-8 by default).

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setBody(constant("{\"orderId\":\"123\"}"))
    .to("alibaba-eventbridge:putEvents?eventBusName=my-bus&eventSource=camel.test&eventType=OrderCreated&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"orderId":"123"}'
        - to:
            uri: alibaba-eventbridge:putEvents
            parameters:
              eventBusName: my-bus
              eventSource: camel.test
              eventType: OrderCreated
              region: cn-hangzhou
              endpoint: 12345.eventbridge.cn-hangzhou.aliyuncs.com
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

### Publish event with Map body (Alibaba Key Dictionary)

```java
Map<String, Object> event = new HashMap<>();
event.put("eventBusName", "my-bus");
event.put("eventSource", "camel.test");
event.put("eventType", "OrderCreated");
event.put("eventSubject", "order/123");
event.put("eventData", Map.of("orderId", "123"));

from("direct:start")
    .setBody(constant(event))
    .to("alibaba-eventbridge:putEvents?region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

### Single-Bus Allowed Event Sources Validation

```java
from("direct:start")
    .setBody(constant(Map.of(
        "eventBusName", "orders-bus",
        "source", "acs:oss:cn-hangzhou:12345:my-bucket",
        "type", "oss:ObjectCreated:PutObject",
        "data", Map.of("file", "invoice.pdf")
    )))
    .to("alibaba-eventbridge:putEvents"
        + "?eventBusName=orders-bus"
        + "&allowedEventSources=RAW(acs:oss:cn-hangzhou:12345:my-bucket -> oss:ObjectCreated:PutObject, oss:ObjectCreated:PostObject; app.orders -> order:created:v1)"
        + "&validateEventSource=true&validateEventType=true"
        + "&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

### Multi-Bus Allowed Event Sources Validation (Batch Publishing)

```java
from("direct:start")
    .setBody(constant(List.of(
        Map.of("eventBusName", "orders-bus", "source", "acs:oss:cn-hangzhou:12345:orders", "type", "oss:ObjectCreated:PutObject", "data", Map.of("file", "image.jpg")),
        Map.of("eventBusName", "payments-bus", "source", "app.payments", "type", "payment:captured:v1", "data", Map.of("amount", 100))
    )))
    .to("alibaba-eventbridge:putEvents"
        + "?allowedEventSources=RAW(orders-bus[acs:oss:cn-hangzhou:12345:orders -> oss:ObjectCreated:PutObject] | payments-bus[app.payments -> payment:captured:v1])"
        + "&validateEventSource=true&validateEventType=true"
        + "&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

### JSON Configuration for Allowed Event Sources

```java
String jsonConfig = """
    {
      "orders-bus": {
        "acs:oss:cn-hangzhou:12345:orders": ["oss:ObjectCreated:PutObject", "oss:ObjectCreated:PostObject"],
        "app.orders": ["order:created:v1"]
      },
      "payments-bus": {
        "app.payments": ["payment:authorized:v1", "payment:captured:v1"]
      }
    }
    """;

from("direct:start")
    .setHeader(AlibabaEventBridgeHeaders.ALLOWED_EVENT_SOURCES, constant(jsonConfig))
    .setBody(constant(Map.of(
        "eventBusName", "orders-bus",
        "source", "app.orders",
        "type", "order:created:v1",
        "data", Map.of("orderId", "ORD-12345")
    )))
    .to("alibaba-eventbridge:putEvents?region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

### Dynamic Header and Property Overrides

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setHeader(AlibabaEventBridgeHeaders.EVENT_BUS_NAME, constant("orders-bus"))
    .setHeader(AlibabaEventBridgeHeaders.VALIDATE_EVENT_SOURCE, constant(true))
    .setHeader(AlibabaEventBridgeHeaders.VALIDATE_EVENT_TYPE, constant(true))
    .setHeader(AlibabaEventBridgeHeaders.ALLOWED_EVENT_SOURCES, constant("acs:oss:cn-hangzhou:12345:bucket -> oss:ObjectCreated:PutObject; app.orders -> order:created:v1"))
    .setBody(constant("{\"orderId\":\"123\"}"))
    .to("alibaba-eventbridge:putEvents?eventSource=app.orders&eventType=order:created:v1&region=cn-hangzhou&endpoint=12345.eventbridge.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAlibabaEventBridgeEventBusName
            expression:
              constant:
                expression: orders-bus
        - setHeader:
            name: CamelAlibabaEventBridgeValidateEventSource
            expression:
              constant:
                expression: "true"
        - setHeader:
            name: CamelAlibabaEventBridgeValidateEventType
            expression:
              constant:
                expression: "true"
        - setHeader:
            name: CamelAlibabaEventBridgeAllowedEventSources
            expression:
              constant:
                expression: "acs:oss:cn-hangzhou:12345:bucket -> oss:ObjectCreated:PutObject; app.orders -> order:created:v1"
        - setBody:
            expression:
              constant:
                expression: '{"orderId":"123"}'
        - to:
            uri: alibaba-eventbridge:putEvents
            parameters:
              eventSource: app.orders
              eventType: order:created:v1
              region: cn-hangzhou
              endpoint: 12345.eventbridge.cn-hangzhou.aliyuncs.com
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

For more examples, see the unit tests in the `camel-alibaba-eventbridge` module.