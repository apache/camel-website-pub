# Telegram

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Telegram component provides access to the [Telegram Bot API](https://core.telegram.org/bots/api). It allows a Camel-based application to send and receive messages by acting as a Bot, participating in direct conversations with normal users, private and public groups or channels.

A Telegram Bot must be created before using this component, following the instructions at the [Telegram Bot developers home](https://core.telegram.org/bots#3-how-do-i-create-a-bot). When a new Bot is created, the [BotFather](https://telegram.me/botfather) provides an **authorization token** corresponding to the Bot. The authorization token is a mandatory parameter for the camel-telegram endpoint.

> **Note**
> To allow the Bot to receive all messages exchanged within a group or channel (not just the ones starting with a '/' character), ask the BotFather to **disable the privacy mode**, using the **/setprivacy** command.

-   **Category**: Cloud, API, Chat
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/telegram.md), [Quarkus](../../camel-quarkus/next/reference/extensions/telegram.md) (JVM and native)
-   **Secrets**: [`authorizationToken`](#_endpoint_query_option_authorizationToken), [`webhookSecretToken`](#_endpoint_query_option_webhookSecretToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-telegram</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-telegram-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-telegram</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-telegram` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
telegram:type[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Usage

The Telegram component supports both consumer and producer endpoints. It can also be used in **reactive chatbot mode** (to consume, then produce messages).

### Producer

The following is a basic example of how to send a message to a Telegram chat through the Telegram Bot API.

**Java**

```java
from("direct:start")
    .to("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: telegram:bots
            parameters:
              authorizationToken: "123456789:insertYourAuthorizationTokenHere"
```

The code `123456789:insertYourAuthorizationTokenHere` is the **authorization token** corresponding to the Bot.

When using the producer endpoint without specifying the **chat id** option, the target chat will be identified using information contained in the body or headers of the message. The following message bodies are allowed for a producer endpoint (messages of type `OutgoingXXXMessage` belong to the package `org.apache.camel.component.telegram.model`)

 
| Java Type | Description |
| --- | --- |
| `OutgoingTextMessage` | To send a text message to a chat |
| `OutgoingPhotoMessage` | To send a photo (JPG, PNG) to a chat, as bytes, or with `photoUrl` as an HTTP URL (Telegram downloads the photo) or the `file_id` of a photo already on the Telegram servers |
| `OutgoingAudioMessage` | To send a mp3 audio to a chat |
| `OutgoingVideoMessage` | To send a mp4 video to a chat |
| `OutgoingDocumentMessage` | To send a file to a chat (any media type) |
| `OutgoingStickerMessage` | To send a sticker to a chat (WEBP) |
| `OutgoingAnswerInlineQuery` | To send answers to an inline query |
| `EditMessageTextMessage` | To edit text and game messages (editMessageText) |
| `EditMessageCaptionMessage` | To edit captions of messages (editMessageCaption) |
| `EditMessageMediaMessage` | To edit animation, audio, document, photo, or video messages. (editMessageMedia) |
| `EditMessageReplyMarkupMessage` | To edit only the reply markup of a message. (editMessageReplyMarkup) |
| `EditMessageDelete` | To delete a message, including service messages. (deleteMessage) |
| `SendLocationMessage` | To send a location (sendLocation) |
| `EditMessageLiveLocationMessage` | To send changes to a live location (editMessageLiveLocation) |
| `StopMessageLiveLocationMessage` | To stop updating a live location message sent by the bot or via the bot (for inline bots) before live\_period expires (stopMessageLiveLocation) |
| `SendVenueMessage` | To send information about a venue (sendVenue) |
| `SendInvoiceMessage` | To send an invoice for payment (sendInvoice) |
| `CreateInvoiceLinkMessage` | To create a link for an invoice (createInvoiceLink) |
| `AnswerShippingQueryMessage` | To reply to shipping queries (answerShippingQuery) |
| `AnswerPreCheckoutQueryMessage` | To respond to a pre-checkout query from a payment (answerPreCheckoutQuery) |
| `SendChatActionMessage` | To send a chat action status like typing, uploading, etc. (sendChatAction) |
| `GetMyStarBalanceMessage` | To get the bot’s current Telegram Star balance (getMyStarBalance) |
| `GetStarTransactionsMessage` | To get the list of bot’s Telegram Star transactions (getStarTransactions) |
| `RefundStarPaymentMessage` | To refund a successful payment in Telegram Stars (refundStarPayment) |
| `EditUserStarSubscriptionMessage` | To cancel or re-enable extension of a subscription paid in Telegram Stars (editUserStarSubscription) |
| `byte[]` | To send any media type supported. It requires the `CamelTelegramMediaType` header to be set to the appropriate media type. With the media type `TEXT`, the bytes are sent as a text message, decoded in the charset of the exchange |
| `InputStream`, `File`, `StreamCache` and other bodies that convert to `byte[]` | With the `CamelTelegramMediaType` header set to a media type other than `TEXT`, the content is read as bytes and sent as that media. Without the header, or with `TEXT`, it is sent as a text message |
| `String` | To send a text message to a chat. It gets converted automatically into a `OutgoingTextMessage` |
| `IncomingMessage` | A received message is sent back as its text. A message without text, such as a photo, is not sent, as for an empty body |

Any other body is sent as text, so marshal a Map or another object first, as it is otherwise sent as its `toString()`. After the call the message body is the `MessageResult` of the call, with the message sent, or a subclass of it, such as `MessageResultString` for `CreateInvoiceLinkMessage`. A message body that is null sends nothing, and stays null.

An answer of Telegram with `"ok": false` fails the exchange with the error code and the description of the answer.

### Consumer

The following is a basic example of how to receive all messages that telegram users are sending to the configured Bot.

**Java**

```java
from("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .bean(ProcessorBean.class);
```

**XML**

```xml
<route>
  <from uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
  <bean ref="myBean"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: telegram:bots
      parameters:
        authorizationToken: "123456789:insertYourAuthorizationTokenHere"
      steps:
        - bean:
            ref: myBean
```

The `MyBean` is a simple bean that will receive the messages

_Java-only: bean class definition_

```java
public class MyBean {

    public void process(String message) {
        // or Exchange, or org.apache.camel.component.telegram.model.IncomingMessage (or both)

        // do process
    }

}
```

Supported types for incoming messages are

 
| Java Type | Description |
| --- | --- |
| `IncomingMessage` | The full object representation of an incoming message or channel post, with the chat id in the `CamelTelegramChatId` header, and a bot command at the start of the text, such as `/start`, in the `CamelTelegramCommand` header |
| `String` | The content of the message, for text messages only |
| `IncomingCallbackQuery` | A callback query, from a button of an inline keyboard, with the chat id of the message of the button in the `CamelTelegramChatId` header (a button of an inline message has no chat) |
| `IncomingInlineQuery` | An inline query |
| `PreCheckoutQuery`, `ShippingQuery`, `PaidMediaPurchased` | The payment updates, of the package `org.apache.camel.component.telegram.model.payments` |

An update of another kind, such as an edited message, gives a message with no body.

### JSON data type transformer

The `telegram:application-json` data type transformer converts Telegram payloads to JSON strings. It accepts:

-   A Telegram model object, of the package `org.apache.camel.component.telegram.model` or one of its sub packages (such as `IncomingMessage`, `IncomingCallbackQuery`, `IncomingInlineQuery`, `Update` or `PreCheckoutQuery`) — serializes it with Jackson, using the field names of the Telegram Bot API and leaving out the fields that are not set. For an incoming update (such as `Update` or `IncomingMessage`) the JSON has the structure that Telegram sends. A `MessageResult` that the producer leaves in the body keeps the structure of the Camel model: the sent message is in the `message` field, next to `ok` and `result`, for example `{"ok":true,"message":{...},"result":false}`.
    
-   A `String` or `byte[]` body — passes through unchanged.
    
-   Other body types pass through unchanged without a `Content-Type` header.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

```yaml
- route:
    from:
      uri: telegram:bots
      parameters:
        authorizationToken: "123456789:insertYourAuthorizationTokenHere"
      steps:
        - transformDataType:
            toType: telegram:application-json
        - log:
            message: "JSON message: ${body}"
```

### Reactive Chat-Bot Example

The reactive chatbot mode is a simple way of using the Camel component to build a simple chatbot that replies directly to chat messages received from the Telegram users.

The following is a basic configuration of the chatbot:

**Java**

```java
from("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .bean(ChatBotLogic.class)
    .to("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere");
```

**XML**

```xml
<route>
  <from uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
  <bean ref="chatBotLogic"/>
  <to uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: telegram:bots
      parameters:
        authorizationToken: "123456789:insertYourAuthorizationTokenHere"
      steps:
        - bean:
            ref: chatBotLogic
        - to:
            uri: telegram:bots
            parameters:
              authorizationToken: "123456789:insertYourAuthorizationTokenHere"
```

The `ChatBotLogic` is a simple bean that implements a generic String-to-String method.

_Java-only: bean class definition_

```java
public class ChatBotLogic {

    public String chatBotProcess(String message) {
        if( "do-not-reply".equals(message) ) {
            return null; // no response in the chat
        }

        return "echo from the bot: " + message; // echoes the message
    }

}
```

Every non-null string returned by the `chatBotProcess` method is automatically routed to the chat that originated the request (as the `CamelTelegramChatId` header is used to route the message).

### Getting the Chat ID

If you want to push messages to a specific Telegram chat when an event occurs, you need to retrieve the corresponding chat ID. The chat ID is not currently shown in the telegram client, but you can obtain it using a simple route.

First, add the bot to the chat where you want to push messages, then run a route like the following one.

**Java**

```java
from("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .to("log:INFO?showHeaders=true");
```

**XML**

```xml
<route>
  <from uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
  <to uri="log:INFO?showHeaders=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: telegram:bots
      parameters:
        authorizationToken: "123456789:insertYourAuthorizationTokenHere"
      steps:
        - to:
            uri: log:INFO
            parameters:
              showHeaders: true
```

Any message received by the bot will be dumped to your log together with information about the chat (`CamelTelegramChatId` header).

Once you get the chat ID, you can use the following sample route to push a message to it.

**Java**

```java
from("timer:tick")
    .setBody().constant("Hello")
    .to("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere&chatId=123456");
```

**XML**

```xml
<route>
    <from uri="timer:tick"/>
    <setBody>
        <constant>Hello</constant>
    </setBody>
    <to uri="telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere&amp;chatId=123456"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:tick
      steps:
        - setBody:
            expression:
              constant:
                expression: Hello
        - to:
            uri: telegram:bots
            parameters:
              authorizationToken: "123456789:insertYourAuthorizationTokenHere"
              chatId: "123456"
```

Note that the corresponding URI parameter is simply `chatId`.

### Customizing keyboard

You can customize the user keyboard instead of asking him to write an option. `OutgoingTextMessage` has the property `ReplyMarkup` which can be used for such a thing.

_Java-only: inline Processor with keyboard builder API_

```java
from("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .process(exchange -> {

        OutgoingTextMessage msg = new OutgoingTextMessage();
        msg.setText("Choose one option!");

        InlineKeyboardButton buttonOptionOneI = InlineKeyboardButton.builder()
                .text("Option One - I").build();

        InlineKeyboardButton buttonOptionOneII = InlineKeyboardButton.builder()
                .text("Option One - II").build();

        InlineKeyboardButton buttonOptionTwoI = InlineKeyboardButton.builder()
                .text("Option Two - I").build();

        ReplyKeyboardMarkup replyMarkup = ReplyKeyboardMarkup.builder()
                .keyboard()
                    .addRow(Arrays.asList(buttonOptionOneI, buttonOptionOneII))
                    .addRow(Arrays.asList(buttonOptionTwoI))
                    .close()
                .oneTimeKeyboard(true)
                .build();

        msg.setReplyMarkup(replyMarkup);

        exchange.getIn().setBody(msg);
    })
    .to("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere");
```

If you want to disable it, the next message must have the property `removeKeyboard` set on `ReplyKeyboardMarkup` object.

_Java-only: inline Processor with keyboard removal_

```java
from("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .process(exchange -> {

        OutgoingTextMessage msg = new OutgoingTextMessage();
        msg.setText("Your answer was accepted!");

        ReplyKeyboardMarkup replyMarkup = ReplyKeyboardMarkup.builder()
                .removeKeyboard(true)
                .build();

        msg.setReplyKeyboardMarkup(replyMarkup);

        exchange.getIn().setBody(msg);
    })
    .to("telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere");
```

### Webhook Mode

The Telegram component supports usage in the **webhook mode** using the **camel-webhook** component.

To enable webhook mode, the application needs a REST component that receives the calls of the webhook, such as [Platform HTTP](platform-http-component.md), which uses the HTTP server of the runtime. With Camel Main, add `camel-platform-http-main` to the `pom.xml` file, and turn on the HTTP server with `camel.server.enabled=true`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-platform-http-main</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

With Spring Boot, add `camel-platform-http-starter` instead. `camel run` has the HTTP server already.

Once done, you need to prepend the webhook URI to the telegram URI you want to use.

In the route below:

**Java**

```java
from("webhook:telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere")
    .to("log:info");
```

**XML**

```xml
<route>
    <from uri="webhook:telegram:bots?authorizationToken=123456789:insertYourAuthorizationTokenHere"/>
    <to uri="log:info"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: webhook:telegram:bots
      parameters:
        authorizationToken: "123456789:insertYourAuthorizationTokenHere"
      steps:
        - to:
            uri: log:info
```

Some endpoints will be exposed by your application and Telegram will be configured to send messages to them. You need to ensure that your server is exposed to the internet and to pass the right value of the **camel.component.webhook.configuration.webhook-external-url** property.

Refer to the **camel-webhook** component documentation for instructions on how to set it.

Camel registers the webhook with a secret token, which Telegram sends back in the `X-Telegram-Bot-Api-Secret-Token` header of every webhook request. A webhook request that does not carry the token is rejected with HTTP 403, and does not reach the route. By default, the token is derived from the authorization token, so it stays the same across restarts and replicas. If the webhook is registered outside Camel, set the `webhookSecretToken` option, and pass the same value as the `secret_token` parameter of the `setWebhook` method of the Telegram Bot API.

The default webhook path is a hash of the endpoint URI, so adding an option to the URI, such as `webhookSecretToken`, changes the path. When the webhook is registered outside Camel, set the path with the `webhookPath` option of the **camel-webhook** component.

Setting `webhookSecretTokenEnabled=false` registers the webhook without a secret token, and accepts webhook requests without verifying them, as earlier versions did.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Telegram endpoint is configured using URI syntax:

```
telegram:type
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **type** (common) | 
**Required** The endpoint type. Currently, only the 'bots' type is supported.

Enum values:

-   bots
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **limit** (consumer) | The maximum number of updates that the consumer receives in one getUpdates request. Telegram accepts values from 1 to 100. | 100 | Integer |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **timeout** (consumer) | The time in seconds that Telegram holds a getUpdates request of the consumer open while no update is available (long polling). With 0, Telegram answers at once (short polling). | 30 | Integer |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **chatId** (producer) | The identifier of the chat, or the @username of a channel, to which the producer sends a message. It is used when neither the message in the body nor the CamelTelegramChatId header sets a chat id. The consumer sets the CamelTelegramChatId header of every message it receives from a chat. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **baseUri** (advanced) | The base URI of the Telegram Bot API, for example of a local Bot API server or of a mock in tests. If not set, the baseUri of the component is used. |  | String |
| **bufferSize** (advanced) | The initial size, in bytes, of the in-memory buffer for the body of a request sent to Telegram. The buffer grows to the size of the content, so it does not limit the size of the media that can be sent. | 8192 | int |
| **client** (advanced) | To use a custom java.net.http.HttpClient for the calls to the Bot API. When set, the proxyHost, proxyPort and proxyType options are not used. If not set, the client of the component is used, or else a new client is created. |  | HttpClient |
| **proxyHost** (proxy) | The host name of the HTTP proxy for the calls of the consumer and the producer to the Bot API. The proxy is used only when proxyPort is set too, and not when the client option is set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy for the calls of the consumer and the producer to the Bot API. The proxy is used only when proxyHost is set too, and not when the client option is set. |  | Integer |
| **proxyType** (proxy) | 

**Deprecated** The type of the proxy. The value is not used: the component always connects through an HTTP proxy, so SOCKS4 and SOCKS5 have no effect. Deprecation note: Not used: the component always connects through an HTTP proxy (proxyHost and proxyPort), as the Java HTTP client does not support SOCKS proxies. Remove the option.

Enum values:

-   HTTP
    
-   SOCKS4
    
-   SOCKS5
    





 | HTTP | TelegramProxyType |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **authorizationToken** (security) | The token of the bot, which BotFather gives when the bot is created. Every call to the Bot API carries it in the request URL. If not set, the authorizationToken of the component is used. |  | String |
| **webhookSecretToken** (security) | The secret token that Telegram sends in the X-Telegram-Bot-Api-Secret-Token header of every webhook request. In webhook mode, Camel registers the webhook with this token, and rejects a webhook request that does not carry it with HTTP 403. Only the characters A-Z, a-z, 0-9, \_ and - are allowed, up to 256 characters. When not set, a token derived from the authorization token is used. Set it when the webhook is registered outside Camel, and register the webhook with the same secret\_token. |  | String |
| **webhookSecretTokenEnabled** (security) | Whether, in webhook mode, Camel registers the webhook with a secret token and rejects a webhook request that does not carry it. Set it to false to restore the behaviour of earlier versions, where the webhook was registered without a secret token and webhook requests were not verified. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.telegram.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **baseUri** (advanced) | The base URI of the Telegram Bot API, for example of a local Bot API server or of a mock in tests. It is used by every endpoint that does not set its own baseUri. | [https://api.telegram.org](https://api.telegram.org) | String |
| **client** (advanced) | To use a custom java.net.http.HttpClient for every endpoint that does not set its own client. The endpoints then do not use the proxy options. |  | HttpClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **authorizationToken** (security) | The token of the bot, used by every endpoint that does not set its own authorizationToken. |  | String |

## Message Headers

The Telegram component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelTelegramChatId** (common) Constant: [`TELEGRAM_CHAT_ID`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_CHAT_ID) | The identifier of the chat. The consumer sets it for a received message or channel post, and for a callback query from a button of a message. The producer sends to this chat when the message in the body has no chat id, and uses the chatId option when this header is not set either. |  | Object |
| **CamelTelegramMediaType** (producer) Constant: [`TELEGRAM_MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_MEDIA_TYPE) | 
The type of the media that the producer sends from a body of binary data, such as a byte array, a stream or a file: TEXT, PHOTO\_PNG, PHOTO\_JPG, AUDIO, VIDEO or DOCUMENT, as a TelegramMediaType or its name. Without this header, a byte array fails, and a stream or a file is sent as text.

Enum values:

-   TEXT
    
-   PHOTO\_PNG
    
-   PHOTO\_JPG
    
-   AUDIO
    
-   VIDEO
    
-   DOCUMENT
    





 |  | TelegramMediaType |
| **CamelTelegramMediaTitleCaption** (producer) Constant: [`TELEGRAM_MEDIA_TITLE_CAPTION`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_MEDIA_TITLE_CAPTION) | The caption of a photo, video or document, or the title of an audio, that the producer sends from a body of binary data as the CamelTelegramMediaType header sets. |  | String |
| **CamelTelegramMediaMarkup** (producer) Constant: [`TELEGRAM_MEDIA_MARKUP`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_MEDIA_MARKUP) | The reply markup, such as an inline keyboard, of a photo, audio, video or document that the producer sends from a body of binary data. It is not used for a text message. |  | ReplyMarkup |
| **CamelTelegramParseMode** (producer) Constant: [`TELEGRAM_PARSE_MODE`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_PARSE_MODE) | 

The parse mode, HTML or MARKDOWN, of a text message that the producer creates from the body, as a TelegramParseMode or its name. MARKDOWN is the legacy Markdown style of Telegram, not MarkdownV2. It is not used when the body is already a Telegram message, such as an OutgoingTextMessage.

Enum values:

-   HTML
    
-   MARKDOWN
    





 |  | TelegramParseMode |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#MESSAGE_TIMESTAMP) | The date of a received message or channel post, in milliseconds since the epoch. The consumer sets it. |  | long |
| **CamelTelegramCommand** (consumer) Constant: [`TELEGRAM_COMMAND`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#TELEGRAM_COMMAND) | The bot command at the start of a received message or channel post, such as /start, with the name of the bot after it when the command has one. The consumer sets it from the first bot\_command entity of the message; the arguments of the command are in the text of the message. |  | String |
| **X-Telegram-Bot-Api-Secret-Token** (consumer) Constant: [`WEBHOOK_SECRET_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#WEBHOOK_SECRET_TOKEN) | The secret token that Telegram sends with each webhook request, an HTTP header. The webhook consumer compares it with the webhookSecretToken when the token is enabled, and removes the header before the route gets the update. |  | String |
| **CamelHttpResponseCode** (consumer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-telegram/latest/org/apache/camel/component/telegram/TelegramConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the webhook response. The webhook consumer sets it to 403 when a request has a missing or wrong secret token, and does not route that request. |  | Integer |

## Message Body

The message body at each side of the Telegram component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `null` | One message per update: an IncomingMessage for a message or a channel post, with the chat id in the CamelTelegramChatId header, and the IncomingCallbackQuery, IncomingInlineQuery, PreCheckoutQuery, ShippingQuery or PaidMediaPurchased of the other updates; no body for an update of another kind, such as an edited message. |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `pojo` or `null` | A message of org.apache.camel.component.telegram.model, such as an OutgoingTextMessage, or text to send as a text message: a Map or another POJO is sent as its toString(), so marshal it first. A byte array, a stream or a file is sent as the photo, audio, video or document the CamelTelegramMediaType header names, or as text when it names TEXT. Without the header, a byte array fails, and a stream or a file is read as text. No body, or an IncomingMessage without text, sends nothing. |
| **Producer output** | `pojo` or `unchanged` | The MessageResult of the call, with the message sent, or a subclass of it such as MessageResultString for createInvoiceLink; an answer with ok=false fails the exchange. No body, or an IncomingMessage without text, is left as it is. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).