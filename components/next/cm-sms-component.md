# CM SMS Gateway

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Camel-Cm-Sms** is an [Apache Camel](http://camel.apache.org/) component for the [CM SMS Gateway](https://www.cmtelecom.com)

It allows integrating [CM SMS API](https://dashboard.onlinesmsgateway.com/docs) in an application as a camel component.

You must have a valid account. More information is available at [CM Telecom](https://www.cmtelecom.com/support).

-   **Category**: Mobile
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/cm-sms.md), [Quarkus](../../camel-quarkus/next/reference/extensions/cm-sms.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cm-sms</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cm-sms-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-cm-sms</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-cm-sms` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Example

```
cm-sms://sgw01.cm.nl/gateway.ashx?defaultFrom=DefaultSender&defaultMaxNumberOfParts=8&productToken=xxxxx
```

The message body is an `org.apache.camel.component.cm.client.SMSMessage`, with the text and the phone number. The following route sends the message body as an SMS to the number in the `phoneNumber` header:

```yaml
- route:
    from:
      uri: direct:sms
      steps:
        - setBody:
            expression:
              groovy:
                expression: "new org.apache.camel.component.cm.client.SMSMessage(body, headers.phoneNumber)"
        - to:
            uri: cm-sms:sgw01.cm.nl/gateway.ashx
            parameters:
              defaultFrom: DefaultSender
              defaultMaxNumberOfParts: 8
              productToken: "{{cm.product-token}}"
```

You can try [this project](https://github.com/oalles/camel-cm-sample) to see how camel-cm-sms can be integrated in a camel route.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The CM SMS Gateway endpoint is configured using URI syntax:

```
cm-sms:host
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The host name and path of the CM.com SMS gateway, without a scheme, such as sgw01.cm.nl/gateway.ashx. The component prepends https:// and sends each message with an HTTP POST to this URL. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **defaultFrom** (producer) | **Required** The sender name (FROM) of the SMS, 1 to 11 characters, used when the SMSMessage has no from of its own. The from of an SMSMessage must be 1 to 11 letters or digits. |  | String |
| **defaultMaxNumberOfParts** (producer) | The maximum number of parts of a multipart message, from 1 to 8. A message that fits the GSM 03.38 character set and is longer than 160 characters is split into parts of 153 characters, where a character of the GSM 03.38 extension table, such as the euro sign or a square or curly bracket, counts as two; any other message is sent as unicode (DCS 8) and is split into parts of 67 characters when it is longer than 70 characters. The component sets MAXIMUMNUMBEROFMESSAGEPARTS to the number of parts needed, capped at this value, and MINIMUMNUMBEROFMESSAGEPARTS to 1; it sets neither when one part is enough or when this value is 1. A message that needs more parts can be truncated. | 8 | int |
| **productToken** (producer) | **Required** The product token of the CM.com account, a UUID, that authenticates the requests. The component sends it in the AUTHENTICATION/PRODUCTTOKEN element of the XML body of each request. A value that is not a UUID fails when the producer is created. |  | String |
| **testConnectionOnStartup** (producer) | Whether the producer checks on startup that the gateway is reachable, by sending an HTTP HEAD request to the gateway URL. The startup fails with a HostUnavailableException when the request fails, such as for an unknown host or a TLS error; any HTTP status code counts as reachable, and the product token is not checked. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.cm-sms.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the CM SMS Gateway component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` (`org.apache.camel.component.cm.client.SMSMessage`) | The SMS as an org.apache.camel.component.cm.client.SMSMessage with the text and the E.164 phone number; text, a Map or no body fails. A message that fails its validation, such as a phone number not in E.164 form, fails. |
| **Producer output** | `unchanged` | The body is left as it was; the call returns nothing and a rejected message fails the exchange. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).