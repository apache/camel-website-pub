# Google Mail Stream

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get a message for each new mail in a Gmail mailbox. To send mails, use the [Google Mail](google-mail-component.md) component.

-   **Category**: Cloud, Mail
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-mail.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-mail.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-mail</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-mail-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-mail</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-mail` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (19) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

This route gets each unread mail of a customer, and logs it:

**Java**

```java
from("google-mail-stream:inbox?query=is:unread from:example.com"
        + "&delay=30000")
    .log("Mail from ${header.CamelGoogleMailStreamFrom}: ${header.CamelGoogleMailStreamSubject}")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="google-mail-stream:inbox?query=is:unread from:example.com&amp;delay=30000"/>
  <log message="Mail from ${header.CamelGoogleMailStreamFrom}: ${header.CamelGoogleMailStreamSubject}"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-mail-stream:inbox
      parameters:
        query: "is:unread from:example.com"
        delay: 30000
      steps:
        - log:
            message: "Mail from ${header.CamelGoogleMailStreamFrom}: ${header.CamelGoogleMailStreamSubject}"
        - log:
            message: "${body}"
```

The body is the text of the mail. The name after `google-mail-stream:` can be anything.

## Login

Your application works with the mails of a person, and this person must allow it. Do this once, as in [Login to Google Workspace](google-summary.md#_login_to_google_workspace): turn on the Gmail API, and get these three values:

```properties
camel.component.google-mail-stream.client-id = {{env:GOOGLE_CLIENT_ID}}
camel.component.google-mail-stream.client-secret = {{env:GOOGLE_CLIENT_SECRET}}
camel.component.google-mail-stream.refresh-token = {{env:GOOGLE_REFRESH_TOKEN}}
camel.component.google-mail-stream.application-name = my-app
```

The scope that you need is `[https://www.googleapis.com/auth/gmail.modify](https://www.googleapis.com/auth/gmail.modify)`.

## Which Mails

After your route, Camel marks the mail as read. So the next poll does not find it again.

 
| Option | What it does |
| --- | --- |
| `query=is:unread from:example.com` | The mails that you want, written as in the search field of Gmail. The default is `is:unread` |
| `labels=INBOX,Work` | Only mails that have all these labels |
| `markAsRead=false` | Leaves the mail unread. Then each poll finds it again, unless your route changes it |
| `maxResults=100` | How many mails to get with one poll. The default is 10 |
| `delay=30000` | Looks for new mails every 30 seconds. The default is half a second, which uses up your [quota](https://developers.google.com/gmail/api/reference/quota) for nothing |
| `raw=true` | The body is the complete mail as Gmail has it, with attachments, encoded as Base64. Without it, you get only the first text in the mail |

The header `CamelGoogleMailId` has the ID of the mail. With it, the [Google Mail](google-mail-component.md) component can change or answer the mail.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Mail Stream endpoint is configured using URI syntax:

```
google-mail-stream:index
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **index** (consumer) | **Required** A name of the endpoint, which only tells endpoints apart. The consumer does not use it: it always reads the mailbox of the authenticated user. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The name of the application, sent to Google in the User-Agent header of each request, for example camel-google-mail/1.0. |  | String |
| **clientId** (consumer) | The OAuth 2.0 client ID of the application. |  | String |
| **delegate** (consumer) | The email address of the user to impersonate with domain-wide delegation of the service account (serviceAccountKey). |  | String |
| **labels** (consumer) | Comma-separated names of the labels a mail must have to be consumed (all of them), such as INBOX or the name of a user label. The names are matched ignoring case; a name that matches no label of the mailbox is ignored. |  | String |
| **markAsRead** (consumer) | Whether to mark the mail as read (remove the UNREAD label) when its exchange completes. When the exchange fails, the mail is marked as unread. | true | boolean |
| **maxResults** (consumer) | The maximum number of mails to consume per poll. Gmail accepts at most 500. | 10 | long |
| **query** (consumer) | The Gmail search query that selects the mails to consume, in the format of the Gmail search box, for example is:unread from:example.com. | is:unread | String |
| **raw** (consumer) | Whether to put the entire mail in the message body as an RFC 2822 formatted and base64url encoded String (the raw field of the Gmail message). When false, the body is the decoded text of the first part of the mail that has data. In raw mode, the subject, from, to, cc, bcc and Message-ID headers are not set. | false | boolean |
| **scopes** (consumer) | The OAuth 2.0 scopes, separated by comma, that set the access the application has to the mailbox, such as [https://www.googleapis.com/auth/gmail.readonly](https://www.googleapis.com/auth/gmail.readonly). See [https://developers.google.com/identity/protocols/oauth2/scopes](https://developers.google.com/identity/protocols/oauth2/scopes) for the scopes of the Gmail API. |  | String |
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
| **accessToken** (security) | The OAuth 2.0 access token. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token. With it, the component obtains a new access token whenever the current one expires, which a long-running application needs. |  | String |
| **serviceAccountKey** (security) | The key of a service account, in JSON format, to authenticate as that service account. A key encoded in Base64 is accepted with the prefix base64:. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-mail-stream.`

All 19 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The name of the application, sent to Google in the User-Agent header of each request, for example camel-google-mail/1.0. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **clientId** (consumer) | The OAuth 2.0 client ID of the application. |  | String |
| **delegate** (consumer) | The email address of the user to impersonate with domain-wide delegation of the service account (serviceAccountKey). |  | String |
| **labels** (consumer) | Comma-separated names of the labels a mail must have to be consumed (all of them), such as INBOX or the name of a user label. The names are matched ignoring case; a name that matches no label of the mailbox is ignored. |  | String |
| **markAsRead** (consumer) | Whether to mark the mail as read (remove the UNREAD label) when its exchange completes. When the exchange fails, the mail is marked as unread. | true | boolean |
| **maxResults** (consumer) | The maximum number of mails to consume per poll. Gmail accepts at most 500. | 10 | long |
| **query** (consumer) | The Gmail search query that selects the mails to consume, in the format of the Gmail search box, for example is:unread from:example.com. | is:unread | String |
| **raw** (consumer) | Whether to put the entire mail in the message body as an RFC 2822 formatted and base64url encoded String (the raw field of the Gmail message). When false, the body is the decoded text of the first part of the mail that has data. In raw mode, the subject, from, to, cc, bcc and Message-ID headers are not set. | false | boolean |
| **scopes** (consumer) | The OAuth 2.0 scopes, separated by comma, that set the access the application has to the mailbox, such as [https://www.googleapis.com/auth/gmail.readonly](https://www.googleapis.com/auth/gmail.readonly). See [https://developers.google.com/identity/protocols/oauth2/scopes](https://developers.google.com/identity/protocols/oauth2/scopes) for the scopes of the Gmail API. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | To use a custom GoogleMailClientFactory as factory for creating the client. The default is BatchGoogleMailClientFactory. |  | GoogleMailClientFactory |
| **configuration** (advanced) | The shared configuration of the component, whose options are the defaults of the options of each endpoint. |  | GoogleMailStreamConfiguration |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **accessToken** (security) | The OAuth 2.0 access token. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token. With it, the component obtains a new access token whenever the current one expires, which a long-running application needs. |  | String |
| **serviceAccountKey** (security) | The key of a service account, in JSON format, to authenticate as that service account. A key encoded in Base64 is accepted with the prefix base64:. |  | String |

## Message Headers

The Google Mail Stream component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleMailStreamTo** (consumer) Constant: [`MAIL_TO`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_TO) | The value of the To header of the mail. |  | String |
| **CamelGoogleMailStreamFrom** (consumer) Constant: [`MAIL_FROM`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_FROM) | The value of the From header of the mail. |  | String |
| **CamelGoogleMailStreamCc** (consumer) Constant: [`MAIL_CC`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_CC) | The value of the Cc header of the mail. |  | String |
| **CamelGoogleMailStreamBcc** (consumer) Constant: [`MAIL_BCC`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_BCC) | The value of the Bcc header of the mail. |  | String |
| **CamelGoogleMailStreamSubject** (consumer) Constant: [`MAIL_SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_SUBJECT) | The value of the Subject header of the mail. |  | String |
| **CamelGoogleMailId** (consumer) Constant: [`MAIL_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_ID) | The Gmail ID of the mail, which is the id parameter of the messages methods of the google-mail component. |  | String |
| **CamelGoogleMailStreamThreadId** (consumer) Constant: [`MAIL_THREAD_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_THREAD_ID) | The Gmail ID of the thread of the mail. |  | String |
| **CamelGoogleMailStreamMessageId** (consumer) Constant: [`MAIL_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_MESSAGE_ID) | The value of the Message-ID header of the mail. |  | String |
| **CamelGoogleMailStreamLabelIds** (consumer) Constant: [`MAIL_LABEL_IDS`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/stream/GoogleMailStreamConstants.html#MAIL_LABEL_IDS) | The IDs of the labels of the mail when the consumer read it, such as INBOX and UNREAD. |  | List |

## Message Body

The message body at each side of the Google Mail Stream component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `null` | 
One message per mail of the query (unread mails by default): the content of the first part of the mail that carries data, such as the text/plain part, decoded as UTF-8 text, or null when no part has data. With raw the whole RFC 2822 mail as base64url-encoded text. The id, subject, from, to and the other mail headers are CamelGoogleMail headers.

-   With `raw=true`: `text`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).