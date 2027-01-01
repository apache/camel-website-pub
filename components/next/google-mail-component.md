# Google Mail

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Work with a Gmail mailbox: send mails, write drafts, and change labels. To get new mails, use the [Google Mail Stream](google-mail-stream-component.md) component.

> **Tip**
> If you only want to send mails, the [Mail](mail-component.md) component is easier to set up. It works with every mail server.

-   **Category**: Cloud, API, Mail
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-mail.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-mail.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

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

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (13) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Example

This route sends a mail. The transformer `google-mail:draft` makes a mail from the body and the headers, and `messages/send` sends it:

**Java**

```java
from("direct:sendMail")
    .setHeader("CamelGoogleMailStreamTo", constant("ann@example.com"))
    .setHeader("CamelGoogleMailStreamSubject", constant("Your order"))
    .setBody(constant("It is on its way."))
    .transformDataType("google-mail:draft")
    .setBody(simple("${body.message}"))
    .to("google-mail:messages/send?userId=me&inBody=content");
```

**XML**

```xml
<route>
  <from uri="direct:sendMail"/>
  <setHeader name="CamelGoogleMailStreamTo">
    <constant>ann@example.com</constant>
  </setHeader>
  <setHeader name="CamelGoogleMailStreamSubject">
    <constant>Your order</constant>
  </setHeader>
  <setBody>
    <constant>It is on its way.</constant>
  </setBody>
  <transformDataType toType="google-mail:draft"/>
  <setBody>
    <simple>${body.message}</simple>
  </setBody>
  <to uri="google-mail:messages/send?userId=me&amp;inBody=content"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sendMail
      steps:
        - setHeader:
            name: CamelGoogleMailStreamTo
            expression:
              constant:
                expression: ann@example.com
        - setHeader:
            name: CamelGoogleMailStreamSubject
            expression:
              constant:
                expression: Your order
        - setBody:
            expression:
              constant:
                expression: It is on its way.
        - transformDataType:
            toType: google-mail:draft
        - setBody:
            expression:
              simple:
                expression: "${body.message}"
        - to:
            uri: google-mail:messages/send
            parameters:
              userId: me
              inBody: content
```

The user `me` is the person who allowed your application to work with the mailbox.

## Login

Your application works with the mails of a person, and this person must allow it. Do this once, as in [Login to Google Workspace](google-summary.md#_login_to_google_workspace): turn on the Gmail API, and get these three values:

```properties
camel.component.google-mail.client-id = {{env:GOOGLE_CLIENT_ID}}
camel.component.google-mail.client-secret = {{env:GOOGLE_CLIENT_SECRET}}
camel.component.google-mail.refresh-token = {{env:GOOGLE_REFRESH_TOKEN}}
camel.component.google-mail.application-name = my-app
```

The scope that you need is `[https://www.googleapis.com/auth/gmail.modify](https://www.googleapis.com/auth/gmail.modify)`.

## Answer a Mail With a Draft

This route gets each new mail, and writes an answer. It saves the answer as a draft, so a person can read it before it is sent:

**Java**

```java
from("google-mail-stream:inbox?delay=30000")
    .setHeader("CamelGoogleMailStreamTo",
        simple("${header.CamelGoogleMailStreamFrom}"))
    .removeHeader("CamelGoogleMailStreamFrom")
    .setBody(constant("Thank you. We will answer soon."))
    .transformDataType("google-mail:draft")
    .to("google-mail:drafts/create?userId=me&inBody=content");
```

**XML**

```xml
<route>
  <from uri="google-mail-stream:inbox?delay=30000"/>
  <setHeader name="CamelGoogleMailStreamTo">
    <simple>${header.CamelGoogleMailStreamFrom}</simple>
  </setHeader>
  <removeHeader name="CamelGoogleMailStreamFrom"/>
  <setBody>
    <constant>Thank you. We will answer soon.</constant>
  </setBody>
  <transformDataType toType="google-mail:draft"/>
  <to uri="google-mail:drafts/create?userId=me&amp;inBody=content"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-mail-stream:inbox
      parameters:
        delay: 30000
      steps:
        - setHeader:
            name: CamelGoogleMailStreamTo
            expression:
              simple:
                expression: "${header.CamelGoogleMailStreamFrom}"
        - removeHeader:
            name: CamelGoogleMailStreamFrom
        - setBody:
            expression:
              constant:
                expression: Thank you. We will answer soon.
        - transformDataType:
            toType: google-mail:draft
        - to:
            uri: google-mail:drafts/create
            parameters:
              userId: me
              inBody: content
```

The transformer makes the mail from the headers below. After `google-mail-stream`, they are still the ones of the customer’s mail. So this route makes the sender the one who gets the answer, and removes the old sender.

 
| Header | What it is in the new mail |
| --- | --- |
| `CamelGoogleMailStreamTo`, `CamelGoogleMailStreamCc`, `CamelGoogleMailStreamBcc` | The people who get it |
| `CamelGoogleMailStreamFrom` | The sender. Leave it out to use the address of the mailbox |
| `CamelGoogleMailStreamSubject` | The subject |
| `CamelGoogleMailStreamThreadId` and `CamelGoogleMailStreamMessageId` | The mail that this one answers. `google-mail-stream` sets them, so Gmail shows the two together |
| `Content-Type` | Set it to `text/html; charset=UTF-8` to send HTML |

## Change Labels

In Gmail, a folder is a label, and so are _unread_ and _starred_. This route moves each new mail from the inbox to the label `Work`:

**Java**

```java
from("google-mail-stream:inbox?delay=30000")
    .setVariable("addLabels", constant("Work"))
    .setVariable("removeLabels", constant("INBOX,UNREAD"))
    .transformDataType("google-mail:update-message-labels")
    .to("google-mail:messages/modify"
        + "?userId=me&inBody=modifyMessageRequest");
```

**XML**

```xml
<route>
  <from uri="google-mail-stream:inbox?delay=30000"/>
  <setVariable name="addLabels">
    <constant>Work</constant>
  </setVariable>
  <setVariable name="removeLabels">
    <constant>INBOX,UNREAD</constant>
  </setVariable>
  <transformDataType toType="google-mail:update-message-labels"/>
  <to uri="google-mail:messages/modify?userId=me&amp;inBody=modifyMessageRequest"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-mail-stream:inbox
      parameters:
        delay: 30000
      steps:
        - setVariable:
            name: addLabels
            expression:
              constant:
                expression: Work
        - setVariable:
            name: removeLabels
            expression:
              constant:
                expression: INBOX,UNREAD
        - transformDataType:
            toType: google-mail:update-message-labels
        - to:
            uri: google-mail:messages/modify
            parameters:
              userId: me
              inBody: modifyMessageRequest
```

The variables have the names of the labels, such as `INBOX`, `UNREAD`, `STARRED`, `SPAM` and `TRASH`, or your own ones. Set at least one of the two variables. The ID of the mail comes from the header `CamelGoogleMailId`.

The transformer asks Gmail for the labels, with the login of the **component**. A login that is only on the endpoint does not work here.

## Call Any Method

Each method of the Google API has an address of its own: `google-mail:apiName/methodName`. The parameters of the method are options. You can also set them in the route, as headers. And with `inBody`, you say which one is the body.

All methods are in the option tables below, and in the [documentation of the Gmail API](https://developers.google.com/gmail/api/reference/rest).

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details. The credential options and the standard parameters `oauthToken`, `key`, `quotaUser`, `userIp` and `callback` of the Google API are never set on the request from options or headers: the client always calls the API with the credential of the endpoint.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Mail endpoint is configured using URI syntax:

```
google-mail:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (common) | 
**Required** The Gmail API resource to call: attachments, drafts, history, labels, messages, threads or users.

Enum values:

-   THREADS
    
-   MESSAGES
    
-   ATTACHMENTS
    
-   LABELS
    
-   HISTORY
    
-   DRAFTS
    
-   USERS
    





 |  | GoogleMailApiName |
| **methodName** (common) | 

**Required** The method to call on the resource selected by apiName, such as send, get or list for messages.

Enum values:

-   batchDelete
    
-   batchModify
    
-   create
    
-   delete
    
-   get
    
-   getProfile
    
-   gmailImport
    
-   insert
    
-   list
    
-   modify
    
-   patch
    
-   send
    
-   stop
    
-   trash
    
-   untrash
    
-   update
    
-   watch
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The name of the application, sent to Google in the User-Agent header of each request, for example camel-google-mail/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application. |  | String |
| **delegate** (common) | The email address of the user to impersonate with domain-wide delegation of the service account (serviceAccountKey). |  | String |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes, separated by comma, that set the access the application has to the mailbox, such as [https://www.googleapis.com/auth/gmail.readonly](https://www.googleapis.com/auth/gmail.readonly). See [https://developers.google.com/identity/protocols/oauth2/scopes](https://developers.google.com/identity/protocols/oauth2/scopes) for the scopes of the Gmail API. |  | String |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-mail.`

All 13 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The name of the application, sent to Google in the User-Agent header of each request, for example camel-google-mail/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application. |  | String |
| **configuration** (common) | The shared configuration of the component, whose options are the defaults of the options of each endpoint. |  | GoogleMailConfiguration |
| **delegate** (common) | The email address of the user to impersonate with domain-wide delegation of the service account (serviceAccountKey). |  | String |
| **scopes** (common) | The OAuth 2.0 scopes, separated by comma, that set the access the application has to the mailbox, such as [https://www.googleapis.com/auth/gmail.readonly](https://www.googleapis.com/auth/gmail.readonly). See [https://developers.google.com/identity/protocols/oauth2/scopes](https://developers.google.com/identity/protocols/oauth2/scopes) for the scopes of the Gmail API. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | To use a custom GoogleMailClientFactory as factory for creating the client. The default is BatchGoogleMailClientFactory. |  | GoogleMailClientFactory |
| **accessToken** (security) | The OAuth 2.0 access token. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token. With it, the component obtains a new access token whenever the current one expires, which a long-running application needs. |  | String |
| **serviceAccountKey** (security) | The key of a service account, in JSON format, to authenticate as that service account. A key encoded in Base64 is accepted with the prefix base64:. |  | String |

## API Parameters (7 APIs)

The Google Mail endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
google-mail:apiName/methodName
```

There are 7 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**attachments**](#_api_attachments) | Both | The attachments collection of methods |
| [**drafts**](#_api_drafts) | Both | The drafts collection of methods |
| [**history**](#_api_history) | Both | The history collection of methods |
| [**labels**](#_api_labels) | Both | The labels collection of methods |
| [**messages**](#_api_messages) | Both | The messages collection of methods |
| [**threads**](#_api_threads) | Both | The threads collection of methods |
| [**users**](#_api_users) | Both | The users collection of methods |

Each API is documented in the following sections to come.

### API: attachments

**Both producer and consumer are supported**

The attachments API is defined in the syntax as follows:

```none
google-mail:attachments/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**get**](#_api_attachments_method_get) |  | Gets the specified message attachment, whose data is base64url-encoded |

#### Method get

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Attachments.Get get(String userId, String messageId, String id);
    

The google-mail/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the attachment | String |
| **messageId** | The ID of the message containing the attachment | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: drafts

**Both producer and consumer are supported**

The drafts API is defined in the syntax as follows:

```none
google-mail:drafts/methodName?[parameters]
```

The 6 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drafts_method_create) |  | Creates a new draft with the DRAFT label |
| [**delete**](#_api_drafts_method_delete) |  | Immediately and permanently deletes the specified draft |
| [**get**](#_api_drafts_method_get) |  | Gets the specified draft |
| [**list**](#_api_drafts_method_list) |  | Lists the drafts in the user’s mailbox, one page per call |
| [**send**](#_api_drafts_method_send) |  | Sends the specified, existing draft to the recipients in the To, Cc and Bcc headers of the email |
| [**update**](#_api_drafts_method_update) |  | Replaces a draft’s content |

#### Method create

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.Create create(String userId, com.google.api.services.gmail.model.Draft content);
    
-   com.google.api.services.gmail.Gmail.Users.Drafts.Create create(String userId, com.google.api.services.gmail.model.Draft content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The draft to create, whose message holds the email as a base64url-encoded RFC 2822 string in its raw field | Draft |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method delete

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.Delete delete(String userId, String id);
    

The google-mail/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the draft to delete | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method get

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.Get get(String userId, String id);
    

The google-mail/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **format** | The format to return the draft in: minimal, full, raw or metadata, default full | String |
| **id** | The ID of the draft to retrieve | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method list

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.List list(String userId);
    

The google-mail/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeSpamTrash** | Include drafts from SPAM and TRASH in the results | Boolean |
| **maxResults** | Maximum number of drafts to return, default 100, at most 500 | Long |
| **pageToken** | Page token to retrieve a specific page of results in the list | String |
| **q** | Only return draft messages matching the specified query | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method send

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.Send send(String userId, com.google.api.services.gmail.model.Draft content);
    
-   com.google.api.services.gmail.Gmail.Users.Drafts.Send send(String userId, com.google.api.services.gmail.model.Draft content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/send API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The draft to send, identified by its id | Draft |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method update

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Drafts.Update update(String userId, String id, com.google.api.services.gmail.model.Draft content);
    
-   com.google.api.services.gmail.Gmail.Users.Drafts.Update update(String userId, String id, com.google.api.services.gmail.model.Draft content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The new content of the draft, whose message holds the email as a base64url-encoded RFC 2822 string in its raw field | Draft |
| **id** | The ID of the draft to update | String |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: history

**Both producer and consumer are supported**

The history API is defined in the syntax as follows:

```none
google-mail:history/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**list**](#_api_history_method_list) |  | Lists the history of all changes to the given mailbox, one page per call |

#### Method list

Signatures:

-   com.google.api.services.gmail.Gmail.Users.History.List list(String userId);
    

The google-mail/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **historyTypes** | The history types to return: messageAdded, messageDeleted, labelAdded or labelRemoved | List |
| **labelId** | Only return messages with a label matching the ID | String |
| **maxResults** | Maximum number of history records to return, default 100, at most 500 | Long |
| **pageToken** | Page token to retrieve a specific page of results in the list | String |
| **startHistoryId** | Required: returns the history records after this ID, taken from the historyId of a message, a thread or a previous response; an outdated ID gives an HTTP 404 error | BigInteger |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: labels

**Both producer and consumer are supported**

The labels API is defined in the syntax as follows:

```none
google-mail:labels/methodName?[parameters]
```

The 6 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_labels_method_create) |  | Creates a new label |
| [**delete**](#_api_labels_method_delete) |  | Immediately and permanently deletes the specified label and removes it from any messages and threads that it is applied to |
| [**get**](#_api_labels_method_get) |  | Gets the specified label |
| [**list**](#_api_labels_method_list) |  | Lists all labels in the user’s mailbox |
| [**patch**](#_api_labels_method_patch) |  | Patches the specified label, changing only the fields that are set |
| [**update**](#_api_labels_method_update) |  | Updates the specified label |

#### Method create

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.Create create(String userId, com.google.api.services.gmail.model.Label content);
    

The google-mail/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The label to create, with its name and optionally its visibility and color | Label |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method delete

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.Delete delete(String userId, String id);
    

The google-mail/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the label to delete | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method get

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.Get get(String userId, String id);
    

The google-mail/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the label to retrieve | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method list

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.List list(String userId);
    

The google-mail/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method patch

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.Patch patch(String userId, String id, com.google.api.services.gmail.model.Label content);
    

The google-mail/patch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The label fields to change | Label |
| **id** | The ID of the label to update | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method update

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Labels.Update update(String userId, String id, com.google.api.services.gmail.model.Label content);
    

The google-mail/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The new label, which replaces all the fields of the label | Label |
| **id** | The ID of the label to update | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: messages

**Both producer and consumer are supported**

The messages API is defined in the syntax as follows:

```none
google-mail:messages/methodName?[parameters]
```

The 11 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**batchDelete**](#_api_messages_method_batchDelete) |  | Deletes many messages by message ID |
| [**batchModify**](#_api_messages_method_batchModify) |  | Modifies the labels on the specified messages |
| [**delete**](#_api_messages_method_delete) |  | Immediately and permanently deletes the specified message |
| [**get**](#_api_messages_method_get) |  | Gets the specified message |
| [**gmailImport**](#_api_messages_method_gmailImport) |  | Imports a message into only this user’s mailbox, with standard email delivery scanning and classification similar to receiving via SMTP |
| [**insert**](#_api_messages_method_insert) |  | Directly inserts a message into only this user’s mailbox similar to IMAP APPEND, bypassing most scanning and classification |
| [**list**](#_api_messages_method_list) |  | Lists the messages in the user’s mailbox, one page per call |
| [**modify**](#_api_messages_method_modify) |  | Modifies the labels on the specified message |
| [**send**](#_api_messages_method_send) |  | Sends the specified message to the recipients in the To, Cc and Bcc headers of the email |
| [**trash**](#_api_messages_method_trash) |  | Moves the specified message to the trash |
| [**untrash**](#_api_messages_method_untrash) |  | Removes the specified message from the trash |

#### Method batchDelete

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.BatchDelete batchDelete(String userId, com.google.api.services.gmail.model.BatchDeleteMessagesRequest batchDeleteMessagesRequest);
    

The google-mail/batchDelete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchDeleteMessagesRequest** | The request with the IDs of the messages to delete | BatchDeleteMessagesRequest |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method batchModify

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.BatchModify batchModify(String userId, com.google.api.services.gmail.model.BatchModifyMessagesRequest batchModifyMessagesRequest);
    

The google-mail/batchModify API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchModifyMessagesRequest** | The request with the IDs of the messages and the IDs of the labels to add and to remove | BatchModifyMessagesRequest |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method delete

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Delete delete(String userId, String id);
    

The google-mail/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the message to delete | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method get

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Get get(String userId, String id);
    

The google-mail/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **format** | The format to return the message in: minimal, full, raw or metadata, default full | String |
| **id** | The ID of the message to retrieve, as returned by messages/list, messages/insert or messages/gmailImport | String |
| **metadataHeaders** | When given and format is METADATA, only include headers specified | List |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method gmailImport

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.GmailImport gmailImport(String userId, com.google.api.services.gmail.model.Message content);
    
-   com.google.api.services.gmail.Gmail.Users.Messages.GmailImport gmailImport(String userId, com.google.api.services.gmail.model.Message content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/gmailImport API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The message to import, with the email as a base64url-encoded RFC 2822 string in its raw field | Message |
| **deleted** | Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator | Boolean |
| **internalDateSource** | Source for Gmail’s internal date of the message: receivedTime or dateHeader, default dateHeader | String |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **neverMarkSpam** | Ignore the Gmail spam classifier decision and never mark this email as SPAM in the mailbox | Boolean |
| **processForCalendar** | Process calendar invites in the email and add any extracted meetings to the Google Calendar for this user | Boolean |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method insert

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Insert insert(String userId, com.google.api.services.gmail.model.Message content);
    
-   com.google.api.services.gmail.Gmail.Users.Messages.Insert insert(String userId, com.google.api.services.gmail.model.Message content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/insert API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The message to insert, with the email as a base64url-encoded RFC 2822 string in its raw field | Message |
| **deleted** | Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator | Boolean |
| **internalDateSource** | Source for Gmail’s internal date of the message: receivedTime or dateHeader, default receivedTime | String |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method list

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.List list(String userId);
    

The google-mail/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeSpamTrash** | Include messages from SPAM and TRASH in the results | Boolean |
| **labelIds** | Only return messages with labels that match all of the specified label IDs | List |
| **maxResults** | Maximum number of messages to return, default 100, at most 500 | Long |
| **pageToken** | Page token to retrieve a specific page of results in the list | String |
| **q** | Only return messages matching the specified query | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method modify

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Modify modify(String userId, String id, com.google.api.services.gmail.model.ModifyMessageRequest modifyMessageRequest);
    

The google-mail/modify API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the message to modify | String |
| **modifyMessageRequest** | The IDs of the labels to add to and to remove from the message | ModifyMessageRequest |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method send

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Send send(String userId, com.google.api.services.gmail.model.Message content);
    
-   com.google.api.services.gmail.Gmail.Users.Messages.Send send(String userId, com.google.api.services.gmail.model.Message content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-mail/send API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The message to send, with the email as a base64url-encoded RFC 2822 string in its raw field | Message |
| **mediaContent** | The email as an RFC 2822 message to upload, with a message content type such as message/rfc822, instead of the raw field of the content | AbstractInputStreamContent |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method trash

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Trash trash(String userId, String id);
    

The google-mail/trash API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the message to Trash | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method untrash

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Messages.Untrash untrash(String userId, String id);
    

The google-mail/untrash API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the message to remove from Trash | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: threads

**Both producer and consumer are supported**

The threads API is defined in the syntax as follows:

```none
google-mail:threads/methodName?[parameters]
```

The 6 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**delete**](#_api_threads_method_delete) |  | Immediately and permanently deletes the specified thread |
| [**get**](#_api_threads_method_get) |  | Gets the specified thread |
| [**list**](#_api_threads_method_list) |  | Lists the threads in the user’s mailbox, one page per call |
| [**modify**](#_api_threads_method_modify) |  | Modifies the labels applied to the thread |
| [**trash**](#_api_threads_method_trash) |  | Moves the specified thread to the trash |
| [**untrash**](#_api_threads_method_untrash) |  | Removes the specified thread from the trash |

#### Method delete

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.Delete delete(String userId, String id);
    

The google-mail/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | ID of the Thread to delete | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method get

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.Get get(String userId, String id);
    

The google-mail/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **format** | The format to return the messages in: full, metadata or minimal, default full | String |
| **id** | The ID of the thread to retrieve | String |
| **metadataHeaders** | When given and format is METADATA, only include headers specified | List |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method list

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.List list(String userId);
    

The google-mail/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeSpamTrash** | Include threads from SPAM and TRASH in the results | Boolean |
| **labelIds** | Only return threads with labels that match all of the specified label IDs | List |
| **maxResults** | Maximum number of threads to return, default 100, at most 500 | Long |
| **pageToken** | Page token to retrieve a specific page of results in the list | String |
| **q** | Only return threads matching the specified query | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method modify

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.Modify modify(String userId, String id, com.google.api.services.gmail.model.ModifyThreadRequest content);
    

The google-mail/modify API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The IDs of the labels to add to and to remove from the thread | ModifyThreadRequest |
| **id** | The ID of the thread to modify | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method trash

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.Trash trash(String userId, String id);
    

The google-mail/trash API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the thread to Trash | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method untrash

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Threads.Untrash untrash(String userId, String id);
    

The google-mail/untrash API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the thread to remove from Trash | String |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

### API: users

**Both producer and consumer are supported**

The users API is defined in the syntax as follows:

```none
google-mail:users/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**getProfile**](#_api_users_method_getProfile) |  | Gets the current user’s Gmail profile |
| [**stop**](#_api_users_method_stop) |  | Stops receiving push notifications for the given user mailbox |
| [**watch**](#_api_users_method_watch) |  | Sets up or updates a push notification watch on the given user mailbox |

#### Method getProfile

Signatures:

-   com.google.api.services.gmail.Gmail.Users.GetProfile getProfile(String userId);
    

The google-mail/getProfile API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method stop

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Stop stop(String userId);
    

The google-mail/stop API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

#### Method watch

Signatures:

-   com.google.api.services.gmail.Gmail.Users.Watch watch(String userId, com.google.api.services.gmail.model.WatchRequest content);
    

The google-mail/watch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The watch request, with the Cloud Pub/Sub topicName that receives the notifications and optionally the labelIds to watch | WatchRequest |
| **userId** | The user’s email address, or the special value me for the authenticated user | String |

In addition to the parameters above, the google-mail API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleMail.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleMail.myParameterNameHere` header.

## Message Headers

The Google Mail component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleMail.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-google-mail/latest/org/apache/camel/component/google/mail/internal/GoogleMailConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelGoogleMail.userId holds the userId parameter. The name without the dot, such as CamelGoogleMailId for the id parameter, works too. |  | Object |

## Message Body

The message body at each side of the Google Mail component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | One message per poll with the return value of the method: a Gmail model object, such as the ListMessagesResponse of messages/list, which is one message and not split per mail. The model classes are GenericJson, which is also a Map of the JSON fields. |
| **Producer input** | `any` | The body is used only when inBody names a parameter of the method, and must then be of the type of that parameter: a Message for content of messages/send, a Draft for content of drafts/create, a ModifyMessageRequest for modifyMessageRequest of messages/modify, or text for id. JSON text or a Map is not turned into a model object: the google-mail:draft and google-mail:update-message-labels transformers build the Draft and the ModifyMessageRequest. Without inBody the arguments come from the options and the CamelGoogleMail. headers.
Not known when `inBody` is set.

 |
| **Producer output** | `pojo` or `null` | The return value of the method: a Gmail model object, such as the Message of messages/send and messages/get, the Draft of drafts/create or the ListMessagesResponse of messages/list; null for the methods without a response, such as the deletes, messages/batchModify and users/stop. The model classes are GenericJson, which is also a Map of the JSON fields. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).