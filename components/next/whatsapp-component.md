# WhatsApp

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The WhatsApp component provides access to the [WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api). It allows a Camel-based application to send messages using a cloud-hosted version of the WhatsApp Business Platform.

Before using this component, you have to set up Developer Assets and Platform Access, following the instructions at the [Register WhatsApp Business Cloud API account](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started#set-up-developer-assets). Once the account is set up, you can navigate to [Meta for Developers Apps](https://developers.facebook.com/apps/?show_reminder=true), to access to the WhatsApp dashboard. There you can get the **authorization token**, **phone number id**, and you can add **recipient phone numbers**, these parameters are mandatory to use the component.

-   **Category**: Cloud, API, Chat
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/whatsapp.md)
-   **Secrets**: [`authorizationToken`](#_endpoint_query_option_authorizationToken), [`webhookSecret`](#_endpoint_query_option_webhookSecret), [`webhookVerifyToken`](#_endpoint_query_option_webhookVerifyToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-whatsapp</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-whatsapp-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-whatsapp` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
whatsapp:phoneNumberId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (16) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Usage

The WhatsApp component supports only producer endpoints.

## Examples

### Producer Example

The following is a basic example of how to send a message to a WhatsApp chat through the Business Cloud API.

in Java DSL

_Java-only: inline Processor lambda with TextMessageRequest construction_

```java
from("direct:start")
	.process(exchange -> {
		 TextMessageRequest request = new TextMessageRequest();
		 request.setTo(insertYourRecipientPhoneNumberHere);
		 request.setText(new TextMessage());
		 request.getText().setBody("This is an auto-generated message from Camel \uD83D\uDC2B");

		 exchange.getIn().setBody(request);
	})
	.to("whatsapp:123456789:insertYourPhoneNumberIdHere?authorizationToken=123456789:insertYourAuthorizationTokenHere");
```

In YAML, a plain-text body can be sent without scripting by setting the `recipient` endpoint option:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: "This is an auto-generated message from Camel"
        - to:
            uri: "whatsapp:{{whatsapp.phone-number-id}}"
            parameters:
              authorizationToken: "{{whatsapp.authorization-token}}"
              recipient: "{{whatsapp.recipient}}"
```

For a recipient that changes per exchange, use the `CamelWhatsAppRecipientPhoneNumberId` message header. It takes precedence over the `recipient` endpoint option for plain-text bodies. Existing structured message requests continue to use their own `to` field.

For more information you can refer to [Cloud API Reference](https://developers.facebook.com/docs/whatsapp/cloud-api/reference), Supported API are: [Messages](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages) and [Media](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/media)

### Webhook Mode

The WhatsApp component supports usage in the **webhook mode** using the **camel-webhook** component.

To enable webhook mode, the application needs a REST component that receives the calls of the webhook, such as [Platform HTTP](platform-http-component.md), which uses the HTTP server of the runtime. With Camel Main, add `camel-platform-http-main` to the `pom.xml` file, and turn on the HTTP server with `camel.server.enabled=true`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-platform-http-main</artifactId>
</dependency>
```

With Spring Boot, add `camel-platform-http-starter` instead. `camel run` has the HTTP server already.

Once done, you need to prepend the webhook URI to the whatsapp URI you want to use.

**Java**

```java
fromF("webhook:whatsapp:%s?authorizationToken=%s&webhookVerifyToken=%s&webhookSecret=%s", "<phoneNumberId>", "<AuthorizationToken>", "<webhookVerifyToken>", "<appSecret>").log("${body}")
```

**YAML**

```yaml
- route:
    from:
      uri: "webhook:whatsapp:{{whatsapp.phone-number-id}}"
      parameters:
        authorizationToken: "{{whatsapp.authorization-token}}"
        webhookVerifyToken: "{{whatsapp.webhook-verify-token}}"
        webhookSecret: "{{whatsapp.app-secret}}"
      steps:
        - log:
            message: "${body}"
```

You can follow the [set up webhooks guide](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks) to enable and configure the webhook. The webhook component will expose an endpoint that can be used into the whatsapp administration console.

WhatsApp signs every event it posts to the webhook with the app secret of the Meta app, in the `X-Hub-Signature-256` header. Set `webhookSecret` to that app secret (from the Meta app dashboard): an event without a valid signature is answered with HTTP 403 and does not reach the route, and an event that reaches the route is answered with an empty HTTP 200. A webhook route without `webhookSecret` fails to start. To accept the events without verifying their signature, for example in development, set `webhookVerification` to `false`.

Refer to the [camel-webhook component](webhook-component.md) documentation for instructions on how to set it.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The WhatsApp endpoint is configured using URI syntax:

```
whatsapp:phoneNumberId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **phoneNumberId** (common) | **Required** The ID of the WhatsApp business phone number (not the phone number itself), from the Meta for Developers app dashboard. The messages are sent from this number, and the media are uploaded for it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **recipient** (producer) | The WhatsApp ID or phone number to receive a plain-text message. The CamelWhatsAppRecipientPhoneNumberId header overrides this option. |  | String |
| **requestTimeout** (producer) | The time in milliseconds to wait for the response headers of the WhatsApp Cloud API to a request. When it expires, the exchange fails with a java.net.http.HttpTimeoutException. 0 or less waits without a timeout. The connect timeout is set on the httpClient. | 30000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiVersion** (advanced) | The version of the Graph API, put in the request URI after baseUri, for example v27.0. If not set, the apiVersion of the component is used (v27.0 by default). |  | String |
| **baseUri** (advanced) | The base URI of the Graph API, for example to test the component against a mock WhatsApp API. If not set, the baseUri of the component is used ([https://graph.facebook.com](https://graph.facebook.com) by default). |  | String |
| **httpClient** (advanced) | A custom java.net.http.HttpClient to call the WhatsApp Cloud API. If not set, the client of the component is used, otherwise an HttpClient that prefers HTTP/2 and has a connect timeout of 10 seconds is created when the endpoint starts. Not used when whatsappService is set. |  | HttpClient |
| **webhookPath** (advanced) | In webhook mode, the path at which the webhook receives the requests of WhatsApp, when the webhook endpoint has no webhookPath of its own; a leading slash is added when missing, and the webhookBasePath of the webhook endpoint, when set, is put in front of it. | camel-whatsapp/webhook | String |
| **whatsappService** (advanced) | A custom WhatsAppService that sends the messages instead of the built-in WhatsApp Cloud API client. When set, httpClient, baseUri and apiVersion are not used, and authorizationToken is not passed to it. |  | WhatsAppService |
| **authorizationToken** (security) | **Required** The access token from the Meta for Developers app dashboard, sent as a Bearer token with every request to the WhatsApp Cloud API. If not set, the authorizationToken of the component is used; creating the endpoint fails when neither is set. |  | String |
| **webhookSecret** (security) | The app secret used to verify the X-Hub-Signature-256 signature of inbound webhook event payloads (from the Meta/WhatsApp app dashboard). An event callback with a missing or invalid signature is rejected with HTTP 403. Required in webhook mode, unless webhookVerification is false. |  | String |
| **webhookVerification** (security) | Whether, in webhook mode, the X-Hub-Signature-256 signature of every event callback is verified with webhookSecret. When true, the webhook route fails to start without webhookSecret. Set it to false to accept event callbacks without verifying their signature, for example in development. | true | boolean |
| **webhookVerifyToken** (security) | The verify token that is set for the webhook in the Meta for Developers app dashboard. In webhook mode, WhatsApp sends it as hub.verify\_token in its verification request, and the hub.challenge is returned only when it matches. If not set, the webhookVerifyToken of the component is used. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.whatsapp.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **phoneNumberId** (common) | **Deprecated** The ID of the WhatsApp business phone number. Deprecation note: Not used: the phone number ID is taken from the endpoint URI, as the phoneNumberId path parameter. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiVersion** (advanced) | The version of the Graph API, put in the request URI after baseUri, for example v27.0. Used by the endpoints that do not set their own apiVersion. | v27.0 | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **baseUri** (advanced) | The base URI of the Graph API, for example to test the component against a mock WhatsApp API. The requests go to baseUri/apiVersion/phoneNumberId/messages, and media uploads to …​/media. Used by the endpoints that do not set their own baseUri. | [https://graph.facebook.com](https://graph.facebook.com) | String |
| **client** (advanced) | A custom java.net.http.HttpClient that the endpoints use to call the WhatsApp Cloud API, unless an endpoint sets its own httpClient. If not set, each endpoint creates an HttpClient that prefers HTTP/2 and has a connect timeout of 10 seconds. |  | HttpClient |
| **webhookVerifyToken** (advanced) | The verify token that is set for the webhook in the Meta for Developers app dashboard. In webhook mode, WhatsApp sends it as hub.verify\_token in its verification request, and the hub.challenge is returned only when it matches. Used by the endpoints that do not set their own webhookVerifyToken. |  | String |
| **authorizationToken** (security) | The access token from the Meta for Developers app dashboard, sent as a Bearer token with every request to the WhatsApp Cloud API. Used by the endpoints that do not set their own authorizationToken. |  | String |

## Message Headers

The WhatsApp component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelWhatsAppPhoneNumberId** (producer) Constant: [`WHATSAPP_PHONE_NUMBER_ID`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#WHATSAPP_PHONE_NUMBER_ID) | **Deprecated** Phone Number ID taken from WhatsApp Meta for Developers Dashboard. Deprecation note: Never read by the component: the phone number ID comes from the endpoint URI, as the phoneNumberId path parameter. |  | Object |
| **CamelWhatsAppRecipientPhoneNumberId** (producer) Constant: [`WHATSAPP_RECIPIENT_PHONE_NUMBER_ID`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#WHATSAPP_RECIPIENT_PHONE_NUMBER_ID) | Recipient WhatsApp ID or phone number for plain-text messages. Overrides the recipient endpoint option. |  | String |
| **CamelHttpMethod** (consumer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#HTTP_METHOD) | In webhook mode, the HTTP method of the request, set by the HTTP server. A GET is a webhook verification request; any other method is an event. |  | String |
| **CamelHttpRawQuery** (consumer) Constant: [`HTTP_RAW_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#HTTP_RAW_QUERY) | In webhook mode, the raw (not decoded) query of a verification request, set by the HTTP server. The hub.mode, hub.verify\_token and hub.challenge parameters are read from it. |  | String |
| **CamelHttpQuery** (consumer) Constant: [`HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#HTTP_QUERY) | In webhook mode, the query of a verification request, set by the HTTP server. Read only when CamelHttpRawQuery is not set. |  | String |
| **X-Hub-Signature-256** (consumer) Constant: [`HUB_SIGNATURE`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#HUB_SIGNATURE) | In webhook mode, the HMAC-SHA256 signature of the event body that WhatsApp sends in the X-Hub-Signature-256 HTTP header (sha256= followed by the hex digest). It is checked against webhookSecret unless webhookVerification is false. |  | String |
| **CamelHttpResponseCode** (consumer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-whatsapp/latest/org/apache/camel/component/whatsapp/WhatsAppConstants.html#HTTP_RESPONSE_CODE) | In webhook mode, the HTTP status code of the response to WhatsApp: 400 or 403 when a verification request or an event is rejected, else 200 for an event, unless the route set another code. |  | Integer |

## Message Body

The message body at each side of the WhatsApp component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `null` | In webhook mode (webhook:whatsapp:…​), the event that WhatsApp posts, as JSON text. The verification request of WhatsApp (a GET) also reaches the route, with the hub.challenge as the body, when hub.mode is subscribe and hub.verify\_token matches webhookVerifyToken; else it is answered with 403 (or 400 when the parameters are missing) and does not reach the route. An event without a valid X-Hub-Signature-256 is answered with 403 and does not reach the route, unless webhookVerification is false. |
| **Consumer reply** | `any` | The body at the end of the route is not sent: an event is answered with an empty 200, and the verification request with the hub.challenge. |
| **Producer input** | `text`, `pojo` or `null` | A String (or body convertible to String) sends a text message to the recipient endpoint option or CamelWhatsAppRecipientPhoneNumberId header. Alternatively, provide a TextMessageRequest, MediaMessageRequest, LocationMessageRequest, ContactMessageRequest, InteractiveMessageRequest, TemplateMessageRequest or UploadMediaRequest. Existing request objects retain their own recipient. No body sends nothing. |
| **Producer output** | `pojo` or `unchanged` | The org.apache.camel.component.whatsapp.model.MessageResponse of WhatsApp, with the ids of the messages sent, or the id of the media uploaded. No body is left as it is. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).