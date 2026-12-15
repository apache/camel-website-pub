# Microsoft Teams

**Since Camel 4.25**

**Both producer and consumer are supported**

The Microsoft Teams component reads the new messages of a Teams channel and posts messages to it, through [Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/resources/teams-api-overview). A Teams Workflows webhook can also be used to post.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-microsoft-teams</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

microsoft-teams:teamId/channelId\[?options\]

The `teamId` and the `channelId` are the IDs that Microsoft Graph uses, such as `19:abc…​@thread.tacv2` for a channel. Both are required.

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

The Microsoft Teams component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | MicrosoftTeamsConfiguration |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages that one poll emits. 0 or less means no limit. | 50 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **graphBaseUrl** (advanced) | The base URL of Microsoft Graph. | [https://graph.microsoft.com/v1.0](https://graph.microsoft.com/v1.0) | String |
| **httpClient** (advanced) | The HTTP client to use, instead of a default one. |  | HttpClient |
| **accessToken** (security) | A ready-made Microsoft Graph access token, used as is and never refreshed. |  | String |
| **authority** (security) | The base URL of the Microsoft identity platform. | [https://login.microsoftonline.com](https://login.microsoftonline.com) | String |
| **clientId** (security) | The client (application) ID of the app registration. |  | String |
| **clientSecret** (security) | The client secret of the app registration, for the client credentials flow. |  | String |
| **refreshToken** (security) | A delegated OAuth refresh token. Posting to a channel through Microsoft Graph needs delegated authentication. |  | String |
| **tenantId** (security) | The ID of the Microsoft Entra (Azure AD) tenant. |  | String |
| **webhookUrl** (security) | The URL of a Teams Workflows webhook that the producer posts to. It is used only when no Graph credentials are set. |  | String |

## Endpoint Options

The Microsoft Teams endpoint is configured using URI syntax:

microsoft-teams:teamId/channelId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **teamId** (common) | **Required** The ID of the team that owns the channel. |  | String |
| **channelId** (common) | **Required** The ID of the channel to read messages from and post messages to. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages that one poll emits. 0 or less means no limit. | 50 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **graphBaseUrl** (advanced) | The base URL of Microsoft Graph. | [https://graph.microsoft.com/v1.0](https://graph.microsoft.com/v1.0) | String |
| **httpClient** (advanced) | The HTTP client to use, instead of a default one. |  | HttpClient |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 60000 | long |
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
| **accessToken** (security) | A ready-made Microsoft Graph access token, used as is and never refreshed. |  | String |
| **authority** (security) | The base URL of the Microsoft identity platform. | [https://login.microsoftonline.com](https://login.microsoftonline.com) | String |
| **clientId** (security) | The client (application) ID of the app registration. |  | String |
| **clientSecret** (security) | The client secret of the app registration, for the client credentials flow. |  | String |
| **refreshToken** (security) | A delegated OAuth refresh token. Posting to a channel through Microsoft Graph needs delegated authentication. |  | String |
| **tenantId** (security) | The ID of the Microsoft Entra (Azure AD) tenant. |  | String |
| **webhookUrl** (security) | The URL of a Teams Workflows webhook that the producer posts to. It is used only when no Graph credentials are set. |  | String |

## Message Headers

The Microsoft Teams component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMicrosoftTeamsMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#MESSAGE_ID) | The ID of the message. |  | String |
| **CamelMicrosoftTeamsTeamId** (consumer) Constant: [`TEAM_ID`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#TEAM_ID) | The ID of the team of the message. |  | String |
| **CamelMicrosoftTeamsChannelId** (consumer) Constant: [`CHANNEL_ID`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#CHANNEL_ID) | The ID of the channel of the message. |  | String |
| **CamelMicrosoftTeamsFrom** (consumer) Constant: [`FROM`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#FROM) | The display name of the author of the message. |  | String |
| **CamelMicrosoftTeamsFromId** (consumer) Constant: [`FROM_ID`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#FROM_ID) | The ID of the author of the message. Unlike the display name, it is unique and the author cannot change it. |  | String |
| **CamelMicrosoftTeamsLastModifiedDateTime** (consumer) Constant: [`LAST_MODIFIED_DATE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#LAST_MODIFIED_DATE_TIME) | When the message was last modified, as sent by Microsoft Graph (ISO 8601). |  | String |
| **CamelMicrosoftTeamsCreatedDateTime** (consumer) Constant: [`CREATED_DATE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#CREATED_DATE_TIME) | When the message was created, as sent by Microsoft Graph (ISO 8601). |  | String |
| **CamelMicrosoftTeamsContentType** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#CONTENT_TYPE) | The content type of the message to post: text or html through Microsoft Graph; text or json to a webhook. | text | String |
| **CamelMicrosoftTeamsMessageText** (consumer) Constant: [`MESSAGE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-microsoft-teams/latest/org/apache/camel/component/microsoft/teams/MicrosoftTeamsConstants.html#MESSAGE_TEXT) | The content of the message body, as text or HTML. |  | String |

## Usage

### Authentication

Microsoft Graph has different rules for reading and for posting to a channel, so choose the credentials by what the endpoint does:

  
| Credentials | Consumer (read) | Producer (post) |
| --- | --- | --- |
| `accessToken` | Yes, with the `ChannelMessage.Read.All` permission. The token is used as is and is never refreshed. | Yes, with a delegated token that has the `ChannelMessage.Send` permission. |
| `tenantId`, `clientId` and `clientSecret` | Yes (client credentials flow). Reading channel messages with an application permission is a protected API of Microsoft that needs their approval for your tenant. | No: Microsoft Graph does not accept application permissions to post to a channel. Use a delegated token or a webhook. |
| `tenantId`, `clientId` and `refreshToken` (plus `clientSecret` for a confidential client) | Yes (delegated). | Yes (delegated, `ChannelMessage.Send`). |
| `webhookUrl` | No. | Yes: the producer posts to a Teams Workflows webhook (see below). It is used only when no Graph credentials are set. |

The secrets (`clientSecret`, `refreshToken`, `accessToken`, `webhookUrl`) are never written to the logs or to the messages of exceptions.

With a `refreshToken`, Microsoft rotates the refresh token on use, and the component keeps the rotated one in memory. It is lost on a restart, and then the configured `refreshToken` is used again, so replace it before it expires (Microsoft sets a fixed lifetime for each refresh token).

### Credentials for all endpoints

The options can also be set once on the component. Each endpoint starts from a copy of them, and the options of its URI replace their values.

```properties
camel.component.microsoft-teams.tenant-id = {{tenant}}
camel.component.microsoft-teams.client-id = {{client}}
camel.component.microsoft-teams.client-secret = {{secret}}
```

### Producer

The producer posts the body of the message, converted to a String, to the channel. The header `CamelMicrosoftTeamsContentType` selects `text` (the default) or `html` when it posts through Microsoft Graph, and `text` (the default) or `json` when it posts to a webhook. When it posts through Microsoft Graph, the ID of the new message is set in the header `CamelMicrosoftTeamsMessageId`. The body of the message is not changed.

An empty body, and a content type that the chosen way of posting does not support, fail the exchange.

```java
from("direct:notify")
    .to("microsoft-teams:{{teamId}}/{{channelId}}?accessToken={{token}}");
```

### Posting to a webhook

Microsoft retired the Office 365 Connectors of Teams, including their incoming webhooks. Use the URL of a webhook of the **Workflows** app, for example from its template _Send webhook alerts to a channel_. See [Create Incoming Webhooks](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook).

With the content type `text`, the producer puts the body in the text block of an Adaptive Card. The card shows basic Markdown, and does not render HTML. With the content type `json`, the body must be a JSON object, and it is sent as it is: use it for your own cards, or for a workflow that expects another format.

```java
from("direct:alert")
    .to("microsoft-teams:{{teamId}}/{{channelId}}?webhookUrl=RAW({{webhookUrl}})");
```

The workflow decides the channel: the `teamId` and the `channelId` of the URI are not sent to the webhook. A success response only means that the webhook accepted the request; the workflow can still fail afterwards, which its run history shows. Teams also limits the size (28 KB) and the rate of the messages. A workflow belongs to a user, so add co-owners to keep it working when that user leaves.

### Consumer

The consumer polls the [delta query](https://learn.microsoft.com/en-us/graph/api/chatmessage-delta) of the channel messages, every `delay` milliseconds (60 seconds by default), and sends one message per new Teams message to the route. The body is the message as the JSON of Microsoft Graph; the headers carry its ID, author (display name and ID), creation and last modification time, and text.

The text in `CamelMicrosoftTeamsMessageText` and in the body is written by the members of the channel, and can be HTML. Treat it as untrusted input. To make decisions on the author, use `CamelMicrosoftTeamsFromId`: the display name in `CamelMicrosoftTeamsFrom` is not unique, and can be changed.

```java
from("microsoft-teams:{{teamId}}/{{channelId}}?tenantId={{tenant}}&clientId={{client}}&clientSecret={{secret}}")
    .to("kafka:teams-messages");
```

Things to know:

-   **The history is not sent.** The first poll only records where the channel stands: the route gets the messages that arrive after the consumer started.
    
-   **An empty channel is supported.** For a channel without messages, Microsoft Graph rejects the second request of the first poll. The consumer then waits for the first messages, and sends those that were created after it started (with five minutes of tolerance for the clocks).
    
-   **The position is kept in memory.** After a restart the consumer starts again from the end of the channel, and the messages posted while it was stopped are not sent.
    
-   **Edited messages are sent again.** Microsoft Graph reports a change of a message (an edit, but also a reaction) as a change of the message, so the route can get the same message ID more than once. An idempotent consumer keyed on the headers `CamelMicrosoftTeamsMessageId` and `CamelMicrosoftTeamsLastModifiedDateTime` removes the repeats.
    
-   **Deleted messages are skipped.** Replies in a thread are not sent: the delta query of Microsoft Graph returns the messages of the channel without their replies.
    
-   **A failed message is not read again.** The position moves forward before the messages are routed, so a message whose exchange fails is not sent again by a later poll. Handle such failures in the route, for example with a dead letter channel.
    
-   **A rejected position starts again.** When Microsoft Graph no longer accepts the stored position (HTTP 410, or HTTP 400 with an error about the delta token or the sync state), the poll fails once, and the next poll starts again from the end of the channel. The messages posted in between are not sent. After any other error the position is kept.
    
-   **The oldest message comes first** in a poll. At most `maxMessagesPerPoll` messages are sent per poll; the others wait for the next poll. With 0 or less there is no limit.
    
-   **Throttling is honored.** When Microsoft Graph answers `429 Too Many Requests`, the consumer waits for the time of the `Retry-After` header (30 seconds when there is none, 1 hour at most) before it polls again.
    
-   A suspended route sends no more messages of the batch in progress; they are sent after the resume.