# Slack

**Since Camel 2.16**

**Both producer and consumer are supported**

The Slack component allows you to connect to an instance of [Slack](http://www.slack.com/) and to send and receive the messages.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-slack</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

To send a message to a channel.

slack:#channel\[?options\]

To send a direct message to a Slack user.

slack:@userID\[?options\]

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

The Slack component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **token** (security) | The OAuth token of a Slack app, a bot token (xoxb-) or a user token (xoxp-), that endpoints use unless they set their own token. The producer needs the chat:write scope, the consumer the history and read scopes of its conversationType, such as channels:history and channels:read. |  | String |
| **webhookUrl** (security) | The URL of a Slack incoming webhook that the producers post the message to as JSON. It starts with [https://hooks.slack.com/services/](https://hooks.slack.com/services/). Endpoints use it unless they set their own webhookUrl, and only when no token is set. |  | String |

## Endpoint Options

The Slack endpoint is configured using URI syntax:

slack:channel

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channel** (common) | **Required** For the producer, where the message goes: a channel name such as #general, a channel ID, or a user ID for a direct message, as chat.postMessage of Slack accepts. For the consumer, the name of the conversation without #, such as general, which it looks up among the conversations of conversationType. A direct message (IM) has no name: give the user ID of the other member, or the ID of the conversation. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serverUrl** (common) | The base URL of the Slack Web API. The consumer, and the producer with a token, call the API methods at this URL followed by /api/. Change it for a proxy or a test server only. | [https://slack.com](https://slack.com) | String |
| **token** (common) | The OAuth token of a Slack app, a bot token (xoxb-) or a user token (xoxp-). The producer posts with chat.postMessage, which needs the chat:write scope, and uses the token instead of webhookUrl when both are set. The consumer requires it, with the history and read scopes of conversationType, such as channels:history and channels:read. |  | String |
| **conversationType** (consumer) | 
The type of the conversation that the consumer reads, which it looks up by its name with conversations.list of Slack: a public channel, a private channel, a group direct message (MPIM) or a direct message (IM), which it looks up by the user ID of the other member or the conversation ID instead. The token needs the scopes of that type, such as groups:history and groups:read for PRIVATE\_CHANNEL.

Enum values:

-   PUBLIC\_CHANNEL
    
-   PRIVATE\_CHANNEL
    
-   MPIM
    
-   IM
    





 | PUBLIC\_CHANNEL | ConversationType |
| **maxResults** (consumer) | The maximum number of messages that the consumer requests from the conversation history at a time. When more new messages are available, the consumer reads the following pages in the same poll. | 10 | int |
| **naturalOrder** (consumer) | Whether the consumer routes the new messages of a poll from the oldest to the newest. By default the most recent message comes first. | false | boolean |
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
| **iconEmoji** (producer) | **Deprecated** An emoji, such as :ghost:, shown as the icon of the messages that the producer sends. Slack applies it only for a bot token with the chat:write.customize scope, or for a legacy incoming webhook. |  | String |
| **iconUrl** (producer) | **Deprecated** The URL of an image shown as the icon of the messages that the producer sends. Slack applies it only for a bot token with the chat:write.customize scope, or for a legacy incoming webhook. iconEmoji takes precedence over it. |  | String |
| **username** (producer) | **Deprecated** The name shown as the author of the messages that the producer sends. Slack applies it only for a bot token with the chat:write.customize scope, or for a legacy incoming webhook. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 10000 | long |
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
| **webhookUrl** (security) | The URL of a Slack incoming webhook that the producer posts the message to as JSON. It starts with [https://hooks.slack.com/services/](https://hooks.slack.com/services/). It is used only when no token is set. The consumer does not use it. |  | String |

## Message Body

The message body at each side of the Slack component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.slack.api.model.Message`) | One message per new message of the conversation, the most recent first, or the oldest first with naturalOrder; the first poll gives the last message of the history. The text is ${body.text}. |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo` | The text of the message, or a com.slack.api.model.Message with its blocks: bytes, a stream or a file are read as text. A Map or another POJO is sent as its toString(): marshal it first. No body sends no text, which Slack rejects. |
| **Producer output** | `unchanged` | Unchanged: the answer of Slack is not kept. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Slack component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `SlackWorld`
Fake: a fake Slack Web API (conversations.history) returned by a mocked Slack.getInstance

Tests: `SlackSuspendDstTest`

 | 

**Covers:**

-   the polling consumer with maxResults and naturalOrder
    
-   the pages of conversations.history (oldest and cursor)
    
-   route suspend and resume while a batch is routed
    

**Faults:**

-   the first page of conversations.history answers ratelimited
    
-   conversations.history answers slowly
    
-   the route is suspended while an exchange is in a downstream call
    

**Invariants:**

-   every offered message is routed at least once
    
-   no message is routed twice
    
-   route slack is started
    
-   consumer polls after the faults cleared
    





 | [CAMEL-25684](https://issues.apache.org/jira/browse/CAMEL-25684)

[CAMEL-25738](https://issues.apache.org/jira/browse/CAMEL-25738)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.html#_running_the_tests) and [Writing a fake world](others/test-dst.html#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).

## Usage

To send a message contained in the message body, a pre-established [Slack incoming webhook](https://api.slack.com/incoming-webhooks) must be configured in Slack, or the producer uses a token of a Slack app.

The producer sends the message body as the text of the message: bytes, a stream or a file are read as text. A `com.slack.api.model.Message` body is sent with its blocks and attachments. Marshal a Map or another object to text first, as it is otherwise sent as its `toString()`. The message body is unchanged after the call.

### Configuring in Spring XML

The SlackComponent with XML must be configured as a Spring bean that contains the incoming webhook url or the app token for the integration as a parameter.

```xml
<bean id="slack" class="org.apache.camel.component.slack.SlackComponent">
    <property name="webhookUrl" value="https://hooks.slack.com/services/YOUR_TEAM_ID/YOUR_BOT_ID/YOUR_WEBHOOK_SECRET"/>
    <property name="token" value="xoxb-YOUR_SLACK_APP_TOKEN"/>
</bean>
```

> **Note**
> for Java, you can configure this using Java code.

### Producer

You can now use a token to send a message instead of WebhookUrl

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:test")
    .to("slack:#random?token=RAW(<YOUR_TOKEN>)");
```

```xml
<route>
  <from uri="direct:test"/>
  <to uri="slack:#random?token=RAW(&lt;YOUR_TOKEN&gt;)"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:test
      steps:
        - to:
            uri: "slack:#random"
            parameters:
              token: "<YOUR_TOKEN>"
```

You can now use the Slack API model to create blocks. You can read more about it here [https://api.slack.com/block-kit](https://api.slack.com/block-kit)

_Java-only: creating Slack Block Kit messages with the API model_

```java
    public void testSlackAPIModelMessage() {
        Message message = new Message();
        message.setBlocks(Collections.singletonList(SectionBlock
                .builder()
                .text(MarkdownTextObject
                        .builder()
                        .text("*Hello from Camel!*")
                        .build())
                .build()));

        template.sendBody(test, message);
    }
```

The message body can be a `com.slack.api.model.Message`, an `org.apache.camel.component.slack.helper.SlackMessage` (text and attachments), or any other body, which is sent as the text of the message. The `channel`, `username`, `iconUrl` and `iconEmoji` options of the endpoint apply to the message sent; the message body itself is not changed by the send.

In webhook mode, the message is posted as JSON with the snake\_case keys Slack reads, such as `icon_emoji`, `thread_ts` and `image_url`. In token mode, the text and the attachments of a `SlackMessage` body are sent, and the text, the blocks and the attachments of a `Message` body.

You’ll need to create a Slack app and use it in your workspace.

For token usage, set the 'OAuth Token'.

> **Important**
> Add the corresponding (`channels:history`, `chat:write`) user token scopes to your app to grant it permission to write messages in the corresponding channel. You’ll also need to invite the Bot or User to the corresponding channel.

For Bot tokens, you’ll need the following permissions:

-   channels:history
    
-   chat:write
    

For User tokens, you’ll need the following permissions:

-   channels:history
    
-   chat:write
    

### Consumer

You can also use a consumer for messages in a channel

-   Java
    
-   XML
    
-   YAML
    

```java
from("slack://general?token=RAW(<YOUR_TOKEN>)&maxResults=1")
    .to("mock:result");
```

```xml
<route>
  <from uri="slack://general?token=RAW(&lt;YOUR_TOKEN&gt;)&amp;maxResults=1"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: slack://general
      parameters:
        token: "<YOUR_TOKEN>"
        maxResults: 1
      steps:
        - to:
            uri: mock:result
```

This way you’ll get the last message from `general` channel, as a `com.slack.api.model.Message`, whose text is `${body.text}`. The consumer will track the timestamp of the last message consumed, and in the next poll it will consume only newer messages in the channel. When more than `maxResults` new messages were posted since the previous poll, the consumer reads the following pages of the conversation history in the same poll (`maxResults` messages per request), so no message is skipped. For a busy channel, set a higher `maxResults` to need fewer requests. If the request for a following page fails, for example because Slack rate limits it (some apps may send only one `conversations.history` request per minute), the consumer routes the most recent messages it has already read, as when it reads one page only, and logs a WARN that the older messages of that poll were skipped.

You’ll need to create a Slack app and use it in your workspace.

Use the 'User OAuth Token' as token for the consumer endpoint.

> **Important**
> Add the corresponding history (`channels:history`, `groups:history`, `mpim:history` and `im:history`) and read (`channels:read`, `groups:read`, `mpim:read` and `im:read`) user token scope to your app to grant it permission to view messages in the corresponding channel.

For Bot tokens, you’ll need the following permissions:

-   channels:history
    
-   groups:history
    
-   im:history
    
-   mpim:history
    
-   channels:read
    
-   groups:read
    
-   im:read
    
-   mpim:read
    

For User tokens, you’ll need the following permissions:

-   channels:history
    
-   groups:history
    
-   im:history
    
-   mpim:history
    
-   channels:read
    
-   groups:read
    
-   im:read
    
-   mpim:read
    

The `naturalOrder` option allows consuming messages from the oldest to the newest. Originally, you would get the newest first and consume backward (`message 3 → message 2 → message 1`)

> **Important**
> The channel / conversation doesn’t need to be public to read the history and messages. Use the `conversationType` option to specify the type of the conversation (`PUBLIC_CHANNEL`,`PRIVATE_CHANNEL`, `MPIM`, `IM`).

The consumer looks up the conversation by its name, given as the channel without `#`. A direct message (`IM`) has no name: for `conversationType=IM`, give the user ID of the other member (such as `U0123ABCD`) or the ID of the conversation (such as `D0123ABCD`) as the channel.