# Google Calendar Stream

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get a message for each new event in a Google calendar. To add events, use the [Google Calendar](google-calendar-component.md) component.

-   **Category**: Cloud
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-calendar.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-calendar.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken), [`emailAddress`](#_endpoint_query_option_emailAddress) and [2 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-calendar</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-calendar-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-calendar</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-calendar` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (38) | [Component Options](#_generated_component) (23) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

This route gets each event that is new or has changed:

**Java**

```java
from("google-calendar-stream:events?calendarId=primary"
        + "&considerLastUpdate=true&delay=60000")
    .log("${header.CamelGoogleCalendarEventId}: ${body.summary}");
```

**XML**

```xml
<route>
  <from uri="google-calendar-stream:events?calendarId=primary&amp;considerLastUpdate=true&amp;delay=60000"/>
  <log message="${header.CamelGoogleCalendarEventId}: ${body.summary}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-calendar-stream:events
      parameters:
        calendarId: primary
        considerLastUpdate: true
        delay: 60000
      steps:
        - log:
            message: "${header.CamelGoogleCalendarEventId}: ${body.summary}"
```

The body is the event (`Event`), with methods such as `body.start` and `body.attendees`. The name after `google-calendar-stream:` can be anything.

## Login

Your application works with the calendar of a person, and this person must allow it. Do this once, as in [Login to Google Workspace](google-summary.md#_login_to_google_workspace): turn on the Google Calendar API, and get these three values:

```properties
camel.component.google-calendar-stream.client-id = {{env:GOOGLE_CLIENT_ID}}
camel.component.google-calendar-stream.client-secret = {{env:GOOGLE_CLIENT_SECRET}}
camel.component.google-calendar-stream.refresh-token = {{env:GOOGLE_REFRESH_TOKEN}}
camel.component.google-calendar-stream.application-name = my-app
```

The scope that you need is `[https://www.googleapis.com/auth/calendar.readonly](https://www.googleapis.com/auth/calendar.readonly)`.

## Which Events

 
| Option | Which events you get |
| --- | --- |
| Nothing set | Each event that is not over yet, and the same event again when it has changed. Each poll reads all events, and Camel leaves out the ones that it knows |
| `considerLastUpdate=true` | The same, and also events that were deleted. After the first poll, Google sends only what is new, so this is faster |
| `syncFlow=true` | The same as above, with the [synchronization](https://developers.google.com/calendar/api/guides/sync) of Google. It does not work together with `query` or `considerLastUpdate` |
| `consumeFromNow=false` | Events of the past too |
| `query=review` | Only events with this word |
| `delay=60000` | Looks for events once a minute. The default is half a second, which uses up your quota for nothing |

Camel remembers in memory which events you have seen. **After a restart, you get them again.** To avoid this, add an [Idempotent Consumer](eips/idempotentConsumer-eip.md) that saves the IDs.

A deleted event has the status `cancelled`: check it with `${body.status}`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Calendar Stream endpoint is configured using URI syntax:

```
google-calendar-stream:index
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **index** (consumer) | **Required** A name of your choice for the endpoint, to tell endpoints apart. The consumer does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The name of the application, sent in the User-Agent header of the requests, for example camel-google-calendar/1.0. |  | String |
| **calendarId** (consumer) | The id of the calendar to read the events from. The keyword primary selects the primary calendar of the user. | primary | String |
| **clientId** (consumer) | The client ID of the OAuth 2.0 application. |  | String |
| **considerLastUpdate** (consumer) | Whether each poll applies the updatedMin filter to only return events modified since the newest last-modification time of the events delivered so far, and also returns events deleted since then. With the default considerLastUpdate=false, every poll scans all events matching the other filters and relies on the in-memory cursor to deduplicate already-delivered events. Cannot be used with syncFlow. | false | boolean |
| **consumeFromNow** (consumer) | Whether to only read the events that end after the current time: each poll sets the timeMin filter to the time of the poll. With syncFlow it is set only on the full sync. | true | boolean |
| **delegate** (consumer) | The email address of the user to impersonate with the domain-wide delegation of the service account. |  | String |
| **maxResults** (consumer) | Maximum number of events returned per Google Calendar API page. With syncFlow=false, all pages are read per poll; otherwise each poll reads one page. | 10 | int |
| **query** (consumer) | Free text search terms: only the events that match them are read (the q parameter of events.list). Cannot be used with syncFlow. |  | String |
| **scopes** (consumer) | The OAuth 2.0 scopes, which set the permissions of the application on the user account, separated by comma. See [https://developers.google.com/identity/protocols/googlescopes](https://developers.google.com/identity/protocols/googlescopes). | [https://www.googleapis.com/auth/calendar](https://www.googleapis.com/auth/calendar) | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **syncFlow** (consumer) | Whether to use the incremental synchronization of the Calendar API with sync tokens: the first poll starts a full sync, and later polls read only the events changed since the previous sync, one page per poll. Cannot be used with query or considerLastUpdate. See [https://developers.google.com/calendar/v3/sync](https://developers.google.com/calendar/v3/sync). | false | boolean |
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
| **accessToken** (security) | The OAuth 2.0 access token. It typically expires after an hour, so set refreshToken for long-term use. |  | String |
| **clientSecret** (security) | The client secret of the OAuth 2.0 application. |  | String |
| **emailAddress** (security) | The email address of the Google service account. |  | String |
| **p12FileName** (security) | The path of the P12 file with the private key of the Google service account. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, with which the component obtains a new access token whenever the current one expires. A long-lived application needs it. |  | String |
| **serviceAccountKey** (security) | The service account key in JSON format, to authenticate the application as a service account. Accepts base64 with the prefix base64:. |  | String |
| **user** (security) | The email address of the user to impersonate in the service account flow. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-calendar-stream.`

All 23 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The name of the application, sent in the User-Agent header of the requests, for example camel-google-calendar/1.0. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **calendarId** (consumer) | The id of the calendar to read the events from. The keyword primary selects the primary calendar of the user. | primary | String |
| **clientId** (consumer) | The client ID of the OAuth 2.0 application. |  | String |
| **configuration** (consumer) | Shared configuration, whose options are the defaults of every endpoint of this component. |  | GoogleCalendarStreamConfiguration |
| **considerLastUpdate** (consumer) | Whether each poll applies the updatedMin filter to only return events modified since the newest last-modification time of the events delivered so far, and also returns events deleted since then. With the default considerLastUpdate=false, every poll scans all events matching the other filters and relies on the in-memory cursor to deduplicate already-delivered events. Cannot be used with syncFlow. | false | boolean |
| **consumeFromNow** (consumer) | Whether to only read the events that end after the current time: each poll sets the timeMin filter to the time of the poll. With syncFlow it is set only on the full sync. | true | boolean |
| **delegate** (consumer) | The email address of the user to impersonate with the domain-wide delegation of the service account. |  | String |
| **maxResults** (consumer) | Maximum number of events returned per Google Calendar API page. With syncFlow=false, all pages are read per poll; otherwise each poll reads one page. | 10 | int |
| **query** (consumer) | Free text search terms: only the events that match them are read (the q parameter of events.list). Cannot be used with syncFlow. |  | String |
| **scopes** (consumer) | The OAuth 2.0 scopes, which set the permissions of the application on the user account, separated by comma. See [https://developers.google.com/identity/protocols/googlescopes](https://developers.google.com/identity/protocols/googlescopes). | [https://www.googleapis.com/auth/calendar](https://www.googleapis.com/auth/calendar) | String |
| **syncFlow** (consumer) | Whether to use the incremental synchronization of the Calendar API with sync tokens: the first poll starts a full sync, and later polls read only the events changed since the previous sync, one page per poll. Cannot be used with query or considerLastUpdate. See [https://developers.google.com/calendar/v3/sync](https://developers.google.com/calendar/v3/sync). | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | The factory that creates the Google Calendar client of each endpoint. The default is BatchGoogleCalendarClientFactory. |  | GoogleCalendarClientFactory |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **accessToken** (security) | The OAuth 2.0 access token. It typically expires after an hour, so set refreshToken for long-term use. |  | String |
| **clientSecret** (security) | The client secret of the OAuth 2.0 application. |  | String |
| **emailAddress** (security) | The email address of the Google service account. |  | String |
| **p12FileName** (security) | The path of the P12 file with the private key of the Google service account. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, with which the component obtains a new access token whenever the current one expires. A long-lived application needs it. |  | String |
| **serviceAccountKey** (security) | The service account key in JSON format, to authenticate the application as a service account. Accepts base64 with the prefix base64:. |  | String |
| **user** (security) | The email address of the user to impersonate in the service account flow. |  | String |

## Message Headers

The Google Calendar Stream component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleCalendarEventId** (consumer) Constant: [`EVENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-calendar/latest/org/apache/camel/component/google/calendar/stream/GoogleCalendarStreamConstants.html#EVENT_ID) | The id of the event in the message body. |  | String |
| **CamelGoogleCalendarCalendarId** (consumer) Constant: [`CALENDAR_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-calendar/latest/org/apache/camel/component/google/calendar/stream/GoogleCalendarStreamConstants.html#CALENDAR_ID) | The id of the calendar the event was read from. |  | String |

## Message Body

The message body at each side of the Google Calendar Stream component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.google.api.services.calendar.model.Event`) | One message per event of the calendar that is new or changed since the last poll, with its id in the CamelGoogleCalendarEventId header. The Event is a GenericJson, which is also a Map of the JSON fields. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).