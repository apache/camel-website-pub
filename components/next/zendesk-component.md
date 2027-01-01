# Zendesk

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Zendesk component provides access to all the zendesk.com APIs accessible using [zendesk-java-client](https://github.com/cloudbees/zendesk-java-client). It allows producing messages to manage Zendesk ticket, user, organization, etc.

-   **Category**: Cloud, API, SaaS
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/zendesk.md), [Quarkus](../../camel-quarkus/next/reference/extensions/zendesk.md) (JVM and native)
-   **Secrets**: [`oauthToken`](#_endpoint_query_option_oauthToken), [`password`](#_endpoint_query_option_password), [`token`](#_endpoint_query_option_token), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-zendesk</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-zendesk-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-zendesk</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-zendesk` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (28) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details.

## Usage

The server and the credentials are component options, for example in `application.properties`:

```properties
camel.component.zendesk.server-url = https://yourcompany.zendesk.com
camel.component.zendesk.username = {{env:ZENDESK_USERNAME}}
camel.component.zendesk.token = {{env:ZENDESK_TOKEN}}
```

The endpoint is the method of the Zendesk client, and `inBody` names the method parameter that the message body is. The following route gets the ticket whose id is the message body. The body after the call is the `Ticket`:

```yaml
- route:
    from:
      uri: direct:ticket
      steps:
        - to:
            uri: zendesk:getTicket
            parameters:
              inBody: id
        - log:
            message: "Ticket ${body.id}: ${body.subject}"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Zendesk endpoint is configured using URI syntax:

```
zendesk:methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **methodName** (common) | 
**Required** The method of the Zendesk client to call, such as getTicket or createTicket.

Enum values:

-   ADD\_TAG\_TO\_ORGANISATIONS
    
-   ADD\_TAG\_TO\_TICKET
    
-   ADD\_TAG\_TO\_TOPICS
    
-   ASSOCIATE\_ATTACHMENTS\_TO\_ARTICLE
    
-   CHANGE\_USER\_PASSWORD
    
-   CREATE\_ARTICLE
    
-   CREATE\_ARTICLE\_1
    
-   CREATE\_ARTICLE\_TRANSLATION
    
-   CREATE\_AUTOMATION
    
-   CREATE\_CATEGORY
    
-   CREATE\_CATEGORY\_TRANSLATION
    
-   CREATE\_COMMENT
    
-   CREATE\_CONTENT\_TAG
    
-   CREATE\_DYNAMIC\_CONTENT\_ITEM
    
-   CREATE\_DYNAMIC\_CONTENT\_ITEM\_VARIANT
    
-   CREATE\_FORUM
    
-   CREATE\_GROUP
    
-   CREATE\_GROUP\_MEMBERSHIP
    
-   CREATE\_GROUP\_MEMBERSHIP\_1
    
-   CREATE\_MACRO
    
-   CREATE\_OR\_UPDATE\_ORGANIZATION
    
-   CREATE\_OR\_UPDATE\_USER
    
-   CREATE\_OR\_UPDATE\_USERS
    
-   CREATE\_OR\_UPDATE\_USERS\_1
    
-   CREATE\_OR\_UPDATE\_USERS\_ASYNC
    
-   CREATE\_ORGANIZATION
    
-   CREATE\_ORGANIZATION\_MEMBERSHIP
    
-   CREATE\_ORGANIZATION\_MEMBERSHIP\_1
    
-   CREATE\_ORGANIZATION\_MEMBERSHIPS
    
-   CREATE\_ORGANIZATION\_MEMBERSHIPS\_1
    
-   CREATE\_ORGANIZATION\_MEMBERSHIPS\_ASYNC
    
-   CREATE\_ORGANIZATIONS
    
-   CREATE\_ORGANIZATIONS\_1
    
-   CREATE\_ORGANIZATIONS\_ASYNC
    
-   CREATE\_PERMISSION\_GROUP
    
-   CREATE\_REQUEST
    
-   CREATE\_SATISFACTION\_RATING
    
-   CREATE\_SATISFACTION\_RATING\_1
    
-   CREATE\_SECTION
    
-   CREATE\_SECTION\_TRANSLATION
    
-   CREATE\_TARGET
    
-   CREATE\_TICKET
    
-   CREATE\_TICKET\_ASYNC
    
-   CREATE\_TICKET\_FIELD
    
-   CREATE\_TICKET\_FORM
    
-   CREATE\_TICKET\_FROM\_TWEET
    
-   CREATE\_TICKET\_IDEMPOTENT
    
-   CREATE\_TICKET\_IDEMPOTENT\_ASYNC
    
-   CREATE\_TICKETS
    
-   CREATE\_TICKETS\_1
    
-   CREATE\_TICKETS\_ASYNC
    
-   CREATE\_TOPIC
    
-   CREATE\_TRIGGER
    
-   CREATE\_UPLOAD
    
-   CREATE\_UPLOAD\_1
    
-   CREATE\_UPLOAD\_2
    
-   CREATE\_UPLOAD\_ARTICLE
    
-   CREATE\_UPLOAD\_ARTICLE\_1
    
-   CREATE\_USER
    
-   CREATE\_USER\_IDENTITY
    
-   CREATE\_USER\_IDENTITY\_1
    
-   CREATE\_USER\_SEGMENT
    
-   CREATE\_USERS
    
-   CREATE\_USERS\_1
    
-   CREATE\_USERS\_ASYNC
    
-   DELETE\_ARTICLE
    
-   DELETE\_ARTICLE\_ATTACHMENT
    
-   DELETE\_ARTICLE\_ATTACHMENT\_1
    
-   DELETE\_ATTACHMENT
    
-   DELETE\_ATTACHMENT\_1
    
-   DELETE\_AUTOMATION
    
-   DELETE\_CATEGORY
    
-   DELETE\_CONTENT\_TAG
    
-   DELETE\_DYNAMIC\_CONTENT\_ITEM
    
-   DELETE\_DYNAMIC\_CONTENT\_ITEM\_VARIANT
    
-   DELETE\_FORUM
    
-   DELETE\_GROUP
    
-   DELETE\_GROUP\_1
    
-   DELETE\_GROUP\_MEMBERSHIP
    
-   DELETE\_GROUP\_MEMBERSHIP\_1
    
-   DELETE\_GROUP\_MEMBERSHIP\_2
    
-   DELETE\_GROUP\_MEMBERSHIP\_3
    
-   DELETE\_ORGANIZATION
    
-   DELETE\_ORGANIZATION\_1
    
-   DELETE\_ORGANIZATION\_MEMBERSHIP
    
-   DELETE\_ORGANIZATION\_MEMBERSHIP\_1
    
-   DELETE\_ORGANIZATION\_MEMBERSHIP\_2
    
-   DELETE\_ORGANIZATION\_MEMBERSHIPS
    
-   DELETE\_ORGANIZATIONS
    
-   DELETE\_PERMISSION\_GROUP
    
-   DELETE\_PERMISSION\_GROUP\_1
    
-   DELETE\_SECTION
    
-   DELETE\_SUSPENDED\_TICKET
    
-   DELETE\_SUSPENDED\_TICKET\_1
    
-   DELETE\_TARGET
    
-   DELETE\_TICKET
    
-   DELETE\_TICKET\_1
    
-   DELETE\_TICKET\_FIELD
    
-   DELETE\_TICKET\_FIELD\_1
    
-   DELETE\_TICKET\_FORM
    
-   DELETE\_TICKET\_FORM\_1
    
-   DELETE\_TICKETS
    
-   DELETE\_TOPIC
    
-   DELETE\_TRANSLATION
    
-   DELETE\_TRANSLATION\_1
    
-   DELETE\_TRIGGER
    
-   DELETE\_UPLOAD
    
-   DELETE\_UPLOAD\_1
    
-   DELETE\_USER
    
-   DELETE\_USER\_1
    
-   DELETE\_USER\_IDENTITY
    
-   DELETE\_USER\_IDENTITY\_1
    
-   DELETE\_USER\_IDENTITY\_2
    
-   DELETE\_USER\_SEGMENT
    
-   DELETE\_USER\_SEGMENT\_1
    
-   DELETE\_USERS
    
-   DOWNLOAD\_ATTACHMENT
    
-   DOWNLOAD\_ATTACHMENT\_1
    
-   EXECUTE\_VIEW
    
-   GET\_ACTIVE\_TRIGGERS
    
-   GET\_ARTICLE
    
-   GET\_ARTICLE\_FROM\_SEARCH
    
-   GET\_ARTICLE\_FROM\_SEARCH\_1
    
-   GET\_ARTICLE\_SUBSCRIPTIONS
    
-   GET\_ARTICLE\_SUBSCRIPTIONS\_1
    
-   GET\_ARTICLE\_TRANSLATIONS
    
-   GET\_ARTICLES
    
-   GET\_ARTICLES\_1
    
-   GET\_ARTICLES\_2
    
-   GET\_ARTICLES\_3
    
-   GET\_ARTICLES\_4
    
-   GET\_ARTICLES\_5
    
-   GET\_ARTICLES\_FROM\_ALL\_LABELS
    
-   GET\_ARTICLES\_FROM\_ANY\_LABELS
    
-   GET\_ARTICLES\_FROM\_PAGE
    
-   GET\_ARTICLES\_INCREMENTALLY
    
-   GET\_ASSIGNABLE\_GROUP\_MEMBERSHIPS
    
-   GET\_ASSIGNABLE\_GROUP\_MEMBERSHIPS\_1
    
-   GET\_ASSIGNABLE\_GROUPS
    
-   GET\_ASSIGNED\_TICKETS\_COUNT\_FOR\_USER
    
-   GET\_ATTACHMENT
    
-   GET\_ATTACHMENT\_1
    
-   GET\_ATTACHMENTS\_FROM\_ARTICLE
    
-   GET\_AUTHENTICATED\_USER
    
-   GET\_AUTO\_COMPLETE\_ORGANIZATIONS
    
-   GET\_AUTOMATION
    
-   GET\_AUTOMATIONS
    
-   GET\_BRANDS
    
-   GET\_CC\_REQUESTS
    
-   GET\_CATEGORIES
    
-   GET\_CATEGORY
    
-   GET\_CATEGORY\_TRANSLATIONS
    
-   GET\_CCD\_TICKETS\_COUNT\_FOR\_USER
    
-   GET\_COMPLIANCE\_DELETION\_STATUSES
    
-   GET\_CONTENT\_TAG
    
-   GET\_CONTENT\_TAGS
    
-   GET\_CONTENT\_TAGS\_1
    
-   GET\_CONTENT\_TAGS\_2
    
-   GET\_CURRENT\_USER
    
-   GET\_CUSTOM\_AGENT\_ROLES
    
-   GET\_CUSTOM\_TICKET\_STATUSES
    
-   GET\_DELETED\_TICKETS
    
-   GET\_DELETED\_TICKETS\_1
    
-   GET\_DYNAMIC\_CONTENT\_ITEM
    
-   GET\_DYNAMIC\_CONTENT\_ITEM\_VARIANT
    
-   GET\_DYNAMIC\_CONTENT\_ITEM\_VARIANTS
    
-   GET\_DYNAMIC\_CONTENT\_ITEMS
    
-   GET\_FORUM
    
-   GET\_FORUMS
    
-   GET\_FORUMS\_1
    
-   GET\_GROUP
    
-   GET\_GROUP\_MEMBERSHIP
    
-   GET\_GROUP\_MEMBERSHIP\_1
    
-   GET\_GROUP\_MEMBERSHIP\_BY\_USER
    
-   GET\_GROUP\_MEMBERSHIPS
    
-   GET\_GROUP\_MEMBERSHIPS\_1
    
-   GET\_GROUP\_ORGANIZATION
    
-   GET\_GROUP\_USERS
    
-   GET\_GROUPS
    
-   GET\_HELP\_CENTER\_LOCALES
    
-   GET\_HOLIDAYS\_FOR\_SCHEDULE
    
-   GET\_HOLIDAYS\_FOR\_SCHEDULE\_1
    
-   GET\_INCREMENTAL\_TICKETS\_RESULT
    
-   GET\_JIRA\_LINKS
    
-   GET\_JOB\_STATUS
    
-   GET\_JOB\_STATUS\_ASYNC
    
-   GET\_JOB\_STATUSES
    
-   GET\_JOB\_STATUSES\_ASYNC
    
-   GET\_LOCALES
    
-   GET\_MACRO
    
-   GET\_MACROS
    
-   GET\_OPEN\_REQUESTS
    
-   GET\_ORGANIZATION
    
-   GET\_ORGANIZATION\_FIELDS
    
-   GET\_ORGANIZATION\_MEMBERSHIP
    
-   GET\_ORGANIZATION\_MEMBERSHIP\_BY\_USER
    
-   GET\_ORGANIZATION\_MEMBERSHIP\_FOR\_USER
    
-   GET\_ORGANIZATION\_MEMBERSHIPS
    
-   GET\_ORGANIZATION\_MEMBERSHIPS\_FOR\_ORG
    
-   GET\_ORGANIZATION\_MEMBERSHIPS\_FOR\_USER
    
-   GET\_ORGANIZATION\_REQUESTS
    
-   GET\_ORGANIZATION\_TICKETS
    
-   GET\_ORGANIZATION\_USERS
    
-   GET\_ORGANIZATIONS
    
-   GET\_ORGANIZATIONS\_1
    
-   GET\_ORGANIZATIONS\_INCREMENTALLY
    
-   GET\_PERMISSION\_GROUP
    
-   GET\_PERMISSION\_GROUPS
    
-   GET\_RECENT\_TICKETS
    
-   GET\_REQUEST
    
-   GET\_REQUEST\_COMMENT
    
-   GET\_REQUEST\_COMMENT\_1
    
-   GET\_REQUEST\_COMMENT\_2
    
-   GET\_REQUEST\_COMMENTS
    
-   GET\_REQUEST\_COMMENTS\_1
    
-   GET\_REQUESTS
    
-   GET\_SATISFACTION\_RATING
    
-   GET\_SATISFACTION\_RATINGS
    
-   GET\_SCHEDULE
    
-   GET\_SCHEDULE\_1
    
-   GET\_SCHEDULES
    
-   GET\_SEARCH\_TICKET\_RESULTS
    
-   GET\_SECTION
    
-   GET\_SECTION\_SUBSCRIPTIONS
    
-   GET\_SECTION\_SUBSCRIPTIONS\_1
    
-   GET\_SECTION\_TRANSLATIONS
    
-   GET\_SECTIONS
    
-   GET\_SECTIONS\_1
    
-   GET\_SECTIONS\_2
    
-   GET\_SOLVED\_REQUESTS
    
-   GET\_SUSPENDED\_TICKETS
    
-   GET\_TARGET
    
-   GET\_TARGETS
    
-   GET\_TICKET
    
-   GET\_TICKET\_AUDIT
    
-   GET\_TICKET\_AUDIT\_1
    
-   GET\_TICKET\_AUDIT\_2
    
-   GET\_TICKET\_AUDITS
    
-   GET\_TICKET\_AUDITS\_1
    
-   GET\_TICKET\_COLLABORATORS
    
-   GET\_TICKET\_COMMENTS
    
-   GET\_TICKET\_COMMENTS\_1
    
-   GET\_TICKET\_FIELD
    
-   GET\_TICKET\_FIELDS
    
-   GET\_TICKET\_FORM
    
-   GET\_TICKET\_FORMS
    
-   GET\_TICKET\_FROM\_SEARCH\_WITH\_EXPORT
    
-   GET\_TICKET\_FROM\_SEARCH\_WITH\_EXPORT\_1
    
-   GET\_TICKET\_INCIDENTS
    
-   GET\_TICKET\_METRIC
    
-   GET\_TICKET\_METRIC\_BY\_TICKET
    
-   GET\_TICKET\_METRICS
    
-   GET\_TICKETS
    
-   GET\_TICKETS\_1
    
-   GET\_TICKETS\_BY\_EXTERNAL\_ID
    
-   GET\_TICKETS\_BY\_EXTERNAL\_ID\_1
    
-   GET\_TICKETS\_COUNT
    
-   GET\_TICKETS\_COUNT\_FOR\_ORGANIZATION
    
-   GET\_TICKETS\_FROM\_SEARCH
    
-   GET\_TICKETS\_INCREMENTALLY
    
-   GET\_TICKETS\_INCREMENTALLY\_1
    
-   GET\_TIME\_ZONES
    
-   GET\_TOPIC
    
-   GET\_TOPICS
    
-   GET\_TOPICS\_1
    
-   GET\_TOPICS\_2
    
-   GET\_TOPICS\_3
    
-   GET\_TOPICS\_BY\_USER
    
-   GET\_TRIGGER
    
-   GET\_TRIGGERS
    
-   GET\_TRIGGERS\_1
    
-   GET\_TWITTER\_MONITORS
    
-   GET\_USER
    
-   GET\_USER\_CCD\_TICKETS
    
-   GET\_USER\_FIELDS
    
-   GET\_USER\_IDENTITIES
    
-   GET\_USER\_IDENTITIES\_1
    
-   GET\_USER\_IDENTITY
    
-   GET\_USER\_IDENTITY\_1
    
-   GET\_USER\_IDENTITY\_2
    
-   GET\_USER\_RELATED\_INFO
    
-   GET\_USER\_REQUESTED\_TICKETS
    
-   GET\_USER\_REQUESTS
    
-   GET\_USER\_REQUESTS\_1
    
-   GET\_USER\_SEGMENT
    
-   GET\_USER\_SEGMENTS
    
-   GET\_USER\_SEGMENTS\_1
    
-   GET\_USER\_SEGMENTS\_APPLICABLE
    
-   GET\_USER\_SUBSCRIPTIONS
    
-   GET\_USER\_SUBSCRIPTIONS\_1
    
-   GET\_USERS
    
-   GET\_USERS\_1
    
-   GET\_USERS\_BY\_EXTERNAL\_IDS
    
-   GET\_USERS\_BY\_EXTERNAL\_IDS\_1
    
-   GET\_USERS\_BY\_ROLE
    
-   GET\_USERS\_INCREMENTALLY
    
-   GET\_VIEW
    
-   GET\_VIEWS
    
-   IMPORT\_TICKET
    
-   IMPORT\_TOPIC
    
-   LIST\_HELP\_CENTER\_LOCALES
    
-   LOOKUP\_ORGANIZATIONS\_BY\_EXTERNAL\_ID
    
-   LOOKUP\_USER\_BY\_EMAIL
    
-   LOOKUP\_USER\_BY\_EXTERNAL\_ID
    
-   MACROS\_SHOW\_CHANGES\_TO\_TICKET
    
-   MACROS\_SHOW\_TICKET\_AFTER\_CHANGES
    
-   MAKE\_PRIVATE\_TICKET\_AUDIT
    
-   MAKE\_PRIVATE\_TICKET\_AUDIT\_1
    
-   MAKE\_PRIVATE\_TICKET\_AUDIT\_2
    
-   MARK\_TICKET\_AS\_SPAM
    
-   MARK\_TICKET\_AS\_SPAM\_1
    
-   MERGE\_USERS
    
-   NOTIFY\_APP
    
-   PERMANENTLY\_DELETE\_TICKET
    
-   PERMANENTLY\_DELETE\_TICKET\_1
    
-   PERMANENTLY\_DELETE\_TICKETS
    
-   PERMANENTLY\_DELETE\_USER
    
-   PERMANENTLY\_DELETE\_USER\_1
    
-   QUEUE\_CREATE\_TICKET\_ASYNC
    
-   REMOVE\_TAG\_FROM\_ORGANISATIONS
    
-   REMOVE\_TAG\_FROM\_TICKET
    
-   REMOVE\_TAG\_FROM\_TOPICS
    
-   REQUEST\_VERIFY\_USER\_IDENTITY
    
-   REQUEST\_VERIFY\_USER\_IDENTITY\_1
    
-   REQUEST\_VERIFY\_USER\_IDENTITY\_2
    
-   RESET\_USER\_PASSWORD
    
-   RESET\_USER\_PASSWORD\_1
    
-   SEARCH\_TRIGGERS
    
-   SEARCH\_TRIGGERS\_1
    
-   SET\_GROUP\_MEMBERSHIP\_AS\_DEFAULT
    
-   SET\_ORGANIZATION\_MEMBERSHIP\_AS\_DEFAULT
    
-   SET\_TAG\_ON\_ORGANISATIONS
    
-   SET\_TAG\_ON\_TICKET
    
-   SET\_TAG\_ON\_TOPICS
    
-   SET\_USER\_PRIMARY\_IDENTITY
    
-   SET\_USER\_PRIMARY\_IDENTITY\_1
    
-   SET\_USER\_PRIMARY\_IDENTITY\_2
    
-   SHOW\_ARTICLE\_TRANSLATION
    
-   SHOW\_CATEGORY\_TRANSLATION
    
-   SHOW\_SECTION\_TRANSLATION
    
-   SUSPEND\_USER
    
-   TRUST\_TICKET\_AUDIT
    
-   TRUST\_TICKET\_AUDIT\_1
    
-   TRUST\_TICKET\_AUDIT\_2
    
-   UNASSIGN\_ORGANIZATION\_MEMBERSHIP
    
-   UNSUSPEND\_USER
    
-   UPDATE\_ARTICLE
    
-   UPDATE\_ARTICLE\_TRANSLATION
    
-   UPDATE\_AUTOMATION
    
-   UPDATE\_CATEGORY
    
-   UPDATE\_CATEGORY\_TRANSLATION
    
-   UPDATE\_CONTENT\_TAG
    
-   UPDATE\_DYNAMIC\_CONTENT\_ITEM
    
-   UPDATE\_DYNAMIC\_CONTENT\_ITEM\_VARIANT
    
-   UPDATE\_FORUM
    
-   UPDATE\_GROUP
    
-   UPDATE\_INSTALLATION
    
-   UPDATE\_MACRO
    
-   UPDATE\_ORGANIZATION
    
-   UPDATE\_ORGANIZATIONS
    
-   UPDATE\_ORGANIZATIONS\_1
    
-   UPDATE\_ORGANIZATIONS\_ASYNC
    
-   UPDATE\_PERMISSION\_GROUP
    
-   UPDATE\_REQUEST
    
-   UPDATE\_SECTION
    
-   UPDATE\_SECTION\_TRANSLATION
    
-   UPDATE\_TICKET
    
-   UPDATE\_TICKET\_FIELD
    
-   UPDATE\_TICKET\_FORM
    
-   UPDATE\_TICKETS
    
-   UPDATE\_TICKETS\_1
    
-   UPDATE\_TICKETS\_ASYNC
    
-   UPDATE\_TOPIC
    
-   UPDATE\_TRIGGER
    
-   UPDATE\_USER
    
-   UPDATE\_USER\_IDENTITY
    
-   UPDATE\_USER\_IDENTITY\_1
    
-   UPDATE\_USER\_SEGMENT
    
-   UPDATE\_USERS
    
-   UPDATE\_USERS\_1
    
-   UPDATE\_USERS\_ASYNC
    
-   VERIFY\_USER\_IDENTITY
    
-   VERIFY\_USER\_IDENTITY\_1
    
-   VERIFY\_USER\_IDENTITY\_2
    
-   WARM\_UP
    





 |  | ZendeskApiMethod |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **serverUrl** (common) | The URL of the Zendesk account, such as [https://yourcompany.zendesk.com](https://yourcompany.zendesk.com). The client adds /api/v2 to it. |  | String |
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
| **oauthToken** (security) | The OAuth access token, sent as a bearer token without username. Not used when password is set; takes precedence over token. |  | String |
| **password** (security) | The password of the Zendesk user, sent with username in basic authentication. Takes precedence over oauthToken and token. |  | String |
| **token** (security) | The Zendesk API token, sent with username as username/token in basic authentication. Not used when password or oauthToken is set. |  | String |
| **username** (security) | The email address of the Zendesk user, sent with password or token in basic authentication. Not used with oauthToken. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.zendesk.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serverUrl** (common) | The URL of the Zendesk account, such as [https://yourcompany.zendesk.com](https://yourcompany.zendesk.com). The client adds /api/v2 to it. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | Component configuration. |  | ZendeskConfiguration |
| **zendesk** (advanced) | A Zendesk client to share. An endpoint uses it only when its connection settings (serverUrl, username, password, token, oauthToken) are equal to those of the component configuration; otherwise the endpoint creates its own client. |  | Zendesk |
| **oauthToken** (security) | The OAuth access token, sent as a bearer token without username. Not used when password is set; takes precedence over token. |  | String |
| **password** (security) | The password of the Zendesk user, sent with username in basic authentication. Takes precedence over oauthToken and token. |  | String |
| **token** (security) | The Zendesk API token, sent with username as username/token in basic authentication. Not used when password or oauthToken is set. |  | String |
| **username** (security) | The email address of the Zendesk user, sent with password or token in basic authentication. Not used with oauthToken. |  | String |

## API Parameters (1 APIs)

The Zendesk endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `methodName` path parameters:

```
zendesk:methodName
```

There are 1 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**DEFAULT**](#_api_DEFAULT) | Both | 
 |

Each API is documented in the following sections to come.

### API: DEFAULT

**Both producer and consumer are supported**

The DEFAULT API is defined in the syntax as follows:

```none
zendesk:DEFAULT/methodName?[parameters]
```

The 288 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**addTagToOrganisations**](#_api_DEFAULT_method_addTagToOrganisations) |  | Adds tags to an organization, and returns all the tags of the organization |
| [**addTagToTicket**](#_api_DEFAULT_method_addTagToTicket) |  | Adds tags to a ticket, and returns all the tags of the ticket |
| [**addTagToTopics**](#_api_DEFAULT_method_addTagToTopics) |  | Adds tags to a forum topic, and returns all the tags of the topic |
| [**associateAttachmentsToArticle**](#_api_DEFAULT_method_associateAttachmentsToArticle) |  | Associates attachments with a Help Center article, up to 20 per call |
| [**changeUserPassword**](#_api_DEFAULT_method_changeUserPassword) |  | Changes the password of a user, given the current password; users can change only their own password |
| [**createArticle**](#_api_DEFAULT_method_createArticle) |  | Creates a Help Center article in the section given by the section ID of the article |
| [**createArticleTranslation**](#_api_DEFAULT_method_createArticleTranslation) |  | Creates a translation of a Help Center article |
| [**createAutomation**](#_api_DEFAULT_method_createAutomation) |  | Creates an automation |
| [**createCategory**](#_api_DEFAULT_method_createCategory) |  | Creates a Help Center category |
| [**createCategoryTranslation**](#_api_DEFAULT_method_createCategoryTranslation) |  | Creates a translation of a Help Center category |
| [**createComment**](#_api_DEFAULT_method_createComment) |  | Adds a comment to a ticket, and returns the updated ticket |
| [**createContentTag**](#_api_DEFAULT_method_createContentTag) |  | Creates a Help Center content tag |
| [**createDynamicContentItem**](#_api_DEFAULT_method_createDynamicContentItem) |  | Creates a dynamic content item |
| [**createDynamicContentItemVariant**](#_api_DEFAULT_method_createDynamicContentItemVariant) |  | Creates a variant of a dynamic content item |
| [**createForum**](#_api_DEFAULT_method_createForum) |  | Creates a forum |
| [**createGroup**](#_api_DEFAULT_method_createGroup) |  | Creates a group |
| [**createGroupMembership**](#_api_DEFAULT_method_createGroupMembership) |  | Creates a group membership, which adds an agent to a group |
| [**createMacro**](#_api_DEFAULT_method_createMacro) |  | Creates a macro |
| [**createOrUpdateOrganization**](#_api_DEFAULT_method_createOrUpdateOrganization) |  | Creates an organization, or updates it when an organization with the same ID or external ID exists |
| [**createOrUpdateUser**](#_api_DEFAULT_method_createOrUpdateUser) |  | Creates a user, or updates it when a user with the same email address or external ID exists |
| [**createOrUpdateUsers**](#_api_DEFAULT_method_createOrUpdateUsers) |  | Creates or updates users in a background job, and returns the job status |
| [**createOrUpdateUsersAsync**](#_api_DEFAULT_method_createOrUpdateUsersAsync) |  | Creates or updates users in a background job, and returns a future of the job status |
| [**createOrganization**](#_api_DEFAULT_method_createOrganization) |  | Creates an organization |
| [**createOrganizationMembership**](#_api_DEFAULT_method_createOrganizationMembership) |  | Creates an organization membership, which adds a user to an organization |
| [**createOrganizationMemberships**](#_api_DEFAULT_method_createOrganizationMemberships) |  | Creates organization memberships in a background job, and returns the job status |
| [**createOrganizationMembershipsAsync**](#_api_DEFAULT_method_createOrganizationMembershipsAsync) |  | Creates organization memberships in a background job, and returns a future of the job status |
| [**createOrganizations**](#_api_DEFAULT_method_createOrganizations) |  | Creates organizations in a background job, and returns the job status |
| [**createOrganizationsAsync**](#_api_DEFAULT_method_createOrganizationsAsync) |  | Creates organizations in a background job, and returns a future of the job status |
| [**createPermissionGroup**](#_api_DEFAULT_method_createPermissionGroup) |  | Creates a Help Center permission group, which defines which agents can edit and publish articles |
| [**createRequest**](#_api_DEFAULT_method_createRequest) |  | Creates a request, which is a ticket as the end user who requests it sees it |
| [**createSatisfactionRating**](#_api_DEFAULT_method_createSatisfactionRating) |  | Creates a satisfaction rating of a solved ticket, as the requester of the ticket |
| [**createSection**](#_api_DEFAULT_method_createSection) |  | Creates a Help Center section in the category given by the category ID of the section |
| [**createSectionTranslation**](#_api_DEFAULT_method_createSectionTranslation) |  | Creates a translation of a Help Center section |
| [**createTarget**](#_api_DEFAULT_method_createTarget) |  | Creates a target; Zendesk no longer supports URL and branded targets since October 2024 (use Zendesk webhooks instead), only email targets |
| [**createTicket**](#_api_DEFAULT_method_createTicket) |  | Creates a ticket |
| [**createTicketAsync**](#_api_DEFAULT_method_createTicketAsync) |  | Creates a ticket, and returns a future of the created ticket |
| [**createTicketField**](#_api_DEFAULT_method_createTicketField) |  | Creates a ticket field |
| [**createTicketForm**](#_api_DEFAULT_method_createTicketForm) |  | Creates a ticket form |
| [**createTicketFromTweet**](#_api_DEFAULT_method_createTicketFromTweet) |  | Creates a ticket from a tweet received by a monitored X (formerly Twitter) handle |
| [**createTicketIdempotent**](#_api_DEFAULT_method_createTicketIdempotent) |  | Creates a ticket with an idempotency key, and returns the ticket together with whether the request was a duplicate of an earlier one |
| [**createTicketIdempotentAsync**](#_api_DEFAULT_method_createTicketIdempotentAsync) |  | Creates a ticket with an idempotency key, and returns a future of the ticket together with whether the request was a duplicate of an earlier one |
| [**createTickets**](#_api_DEFAULT_method_createTickets) |  | Creates tickets in a background job, up to 100 per call, and returns the job status |
| [**createTicketsAsync**](#_api_DEFAULT_method_createTicketsAsync) |  | Creates tickets in a background job, up to 100 per call, and returns a future of the job status |
| [**createTopic**](#_api_DEFAULT_method_createTopic) |  | Creates a forum topic |
| [**createTrigger**](#_api_DEFAULT_method_createTrigger) |  | Creates a ticket trigger |
| [**createUpload**](#_api_DEFAULT_method_createUpload) |  | Uploads a file, and returns the upload with the token to attach the file to a ticket comment |
| [**createUploadArticle**](#_api_DEFAULT_method_createUploadArticle) |  | Uploads a file as an attachment of a Help Center article |
| [**createUser**](#_api_DEFAULT_method_createUser) |  | Creates a user |
| [**createUserIdentity**](#_api_DEFAULT_method_createUserIdentity) |  | Adds an identity, such as an email address or phone number, to a user |
| [**createUserSegment**](#_api_DEFAULT_method_createUserSegment) |  | Creates a Help Center user segment, which defines who can view Help Center content |
| [**createUsers**](#_api_DEFAULT_method_createUsers) |  | Creates users in a background job, and returns the job status |
| [**createUsersAsync**](#_api_DEFAULT_method_createUsersAsync) |  | Creates users in a background job, and returns a future of the job status |
| [**deleteArticle**](#_api_DEFAULT_method_deleteArticle) |  | Deletes a Help Center article |
| [**deleteArticleAttachment**](#_api_DEFAULT_method_deleteArticleAttachment) |  | Deletes an attachment of a Help Center article |
| [**deleteAttachment**](#_api_DEFAULT_method_deleteAttachment) |  | Deletes an attachment |
| [**deleteAutomation**](#_api_DEFAULT_method_deleteAutomation) |  | Deletes an automation |
| [**deleteCategory**](#_api_DEFAULT_method_deleteCategory) |  | Deletes a Help Center category |
| [**deleteContentTag**](#_api_DEFAULT_method_deleteContentTag) |  | Deletes a Help Center content tag |
| [**deleteDynamicContentItem**](#_api_DEFAULT_method_deleteDynamicContentItem) |  | Deletes a dynamic content item |
| [**deleteDynamicContentItemVariant**](#_api_DEFAULT_method_deleteDynamicContentItemVariant) |  | Deletes a variant of a dynamic content item |
| [**deleteForum**](#_api_DEFAULT_method_deleteForum) |  | Deletes a forum |
| [**deleteGroup**](#_api_DEFAULT_method_deleteGroup) |  | Deletes a group |
| [**deleteGroupMembership**](#_api_DEFAULT_method_deleteGroupMembership) |  | Deletes a group membership, which removes an agent from a group |
| [**deleteOrganization**](#_api_DEFAULT_method_deleteOrganization) |  | Deletes an organization |
| [**deleteOrganizationMembership**](#_api_DEFAULT_method_deleteOrganizationMembership) |  | Deletes an organization membership, which removes a user from an organization |
| [**deleteOrganizationMemberships**](#_api_DEFAULT_method_deleteOrganizationMemberships) |  | Deletes organization memberships |
| [**deleteOrganizations**](#_api_DEFAULT_method_deleteOrganizations) |  | Deletes organizations in a background job, and returns the job status |
| [**deletePermissionGroup**](#_api_DEFAULT_method_deletePermissionGroup) |  | Deletes a Help Center permission group |
| [**deleteSection**](#_api_DEFAULT_method_deleteSection) |  | Deletes a Help Center section |
| [**deleteSuspendedTicket**](#_api_DEFAULT_method_deleteSuspendedTicket) |  | Deletes a suspended ticket |
| [**deleteTarget**](#_api_DEFAULT_method_deleteTarget) |  | Deletes a target |
| [**deleteTicket**](#_api_DEFAULT_method_deleteTicket) |  | Deletes a ticket; a deleted ticket can be restored until it is deleted permanently |
| [**deleteTicketField**](#_api_DEFAULT_method_deleteTicketField) |  | Deletes a ticket field |
| [**deleteTicketForm**](#_api_DEFAULT_method_deleteTicketForm) |  | Deletes a ticket form |
| [**deleteTickets**](#_api_DEFAULT_method_deleteTickets) |  | Deletes tickets in a background job, up to 100 per call, and returns the job status |
| [**deleteTopic**](#_api_DEFAULT_method_deleteTopic) |  | Deletes a forum topic |
| [**deleteTranslation**](#_api_DEFAULT_method_deleteTranslation) |  | Deletes a Help Center translation of an article, section or category; the only translation of an item cannot be deleted |
| [**deleteTrigger**](#_api_DEFAULT_method_deleteTrigger) |  | Deletes a ticket trigger |
| [**deleteUpload**](#_api_DEFAULT_method_deleteUpload) |  | Deletes an upload that is not attached to a ticket comment yet |
| [**deleteUser**](#_api_DEFAULT_method_deleteUser) |  | Deletes a user; a deleted user can be deleted permanently afterwards |
| [**deleteUserIdentity**](#_api_DEFAULT_method_deleteUserIdentity) |  | Deletes an identity of a user |
| [**deleteUserSegment**](#_api_DEFAULT_method_deleteUserSegment) |  | Deletes a Help Center user segment |
| [**deleteUsers**](#_api_DEFAULT_method_deleteUsers) |  | Deletes users in a background job, and returns the job status |
| [**downloadAttachment**](#_api_DEFAULT_method_downloadAttachment) |  | Downloads the content of an attachment to a local file, and returns the path of the file |
| [**executeView**](#_api_DEFAULT_method_executeView) |  | Executes a view, and returns the first page of its rows with the columns of the view, as an Optional of an ExecutedViewPage |
| [**getActiveTriggers**](#_api_DEFAULT_method_getActiveTriggers) |  | Gets the active ticket triggers |
| [**getArticle**](#_api_DEFAULT_method_getArticle) |  | Gets a Help Center article |
| [**getArticleFromSearch**](#_api_DEFAULT_method_getArticleFromSearch) |  | Searches the Help Center articles |
| [**getArticleSubscriptions**](#_api_DEFAULT_method_getArticleSubscriptions) |  | Gets the subscriptions to a Help Center article |
| [**getArticleTranslations**](#_api_DEFAULT_method_getArticleTranslations) |  | Gets the translations of a Help Center article |
| [**getArticles**](#_api_DEFAULT_method_getArticles) |  | Gets the Help Center articles: all of them, or those of a locale, a category or a section |
| [**getArticlesFromAllLabels**](#_api_DEFAULT_method_getArticlesFromAllLabels) |  | Gets the Help Center articles of the en-us locale that have all the given labels |
| [**getArticlesFromAnyLabels**](#_api_DEFAULT_method_getArticlesFromAnyLabels) |  | Searches the Help Center articles that have any of the given labels |
| [**getArticlesFromPage**](#_api_DEFAULT_method_getArticlesFromPage) |  | Gets one page of the Help Center articles |
| [**getArticlesIncrementally**](#_api_DEFAULT_method_getArticlesIncrementally) |  | Gets the Help Center articles changed since a given time |
| [**getAssignableGroupMemberships**](#_api_DEFAULT_method_getAssignableGroupMemberships) |  | Gets the assignable group memberships, of all the groups or of one group |
| [**getAssignableGroups**](#_api_DEFAULT_method_getAssignableGroups) |  | Gets the groups that tickets can be assigned to |
| [**getAssignedTicketsCountForUser**](#_api_DEFAULT_method_getAssignedTicketsCountForUser) |  | Gets the approximate number of tickets assigned to a user |
| [**getAttachment**](#_api_DEFAULT_method_getAttachment) |  | Gets the details of an attachment, with the URL of its content |
| [**getAttachmentsFromArticle**](#_api_DEFAULT_method_getAttachmentsFromArticle) |  | Gets the attachments of a Help Center article |
| [**getAuthenticatedUser**](#_api_DEFAULT_method_getAuthenticatedUser) |  | Gets the user that the component authenticates as |
| [**getAutoCompleteOrganizations**](#_api_DEFAULT_method_getAutoCompleteOrganizations) |  | Gets the organizations whose names start with the given text |
| [**getAutomation**](#_api_DEFAULT_method_getAutomation) |  | Gets an automation |
| [**getAutomations**](#_api_DEFAULT_method_getAutomations) |  | Gets all the automations |
| [**getBrands**](#_api_DEFAULT_method_getBrands) |  | Gets all the brands |
| [**getCCRequests**](#_api_DEFAULT_method_getCCRequests) |  | Gets the requests on which the authenticated user is CC’d |
| [**getCategories**](#_api_DEFAULT_method_getCategories) |  | Gets all the Help Center categories |
| [**getCategory**](#_api_DEFAULT_method_getCategory) |  | Gets a Help Center category |
| [**getCategoryTranslations**](#_api_DEFAULT_method_getCategoryTranslations) |  | Gets the translations of a Help Center category |
| [**getCcdTicketsCountForUser**](#_api_DEFAULT_method_getCcdTicketsCountForUser) |  | Gets the approximate number of tickets on which a user is CC’d |
| [**getComplianceDeletionStatuses**](#_api_DEFAULT_method_getComplianceDeletionStatuses) |  | Gets the statuses of the compliance (GDPR) deletion of a user |
| [**getContentTag**](#_api_DEFAULT_method_getContentTag) |  | Gets a Help Center content tag |
| [**getContentTags**](#_api_DEFAULT_method_getContentTags) |  | Gets the Help Center content tags |
| [**getCurrentUser**](#_api_DEFAULT_method_getCurrentUser) |  | Gets the user that the component authenticates as |
| [**getCustomAgentRoles**](#_api_DEFAULT_method_getCustomAgentRoles) |  | Gets the custom agent roles |
| [**getCustomTicketStatuses**](#_api_DEFAULT_method_getCustomTicketStatuses) |  | Gets the custom ticket statuses |
| [**getDeletedTickets**](#_api_DEFAULT_method_getDeletedTickets) |  | Gets the deleted tickets that are not deleted permanently yet |
| [**getDynamicContentItem**](#_api_DEFAULT_method_getDynamicContentItem) |  | Gets a dynamic content item |
| [**getDynamicContentItemVariant**](#_api_DEFAULT_method_getDynamicContentItemVariant) |  | Gets a variant of a dynamic content item |
| [**getDynamicContentItemVariants**](#_api_DEFAULT_method_getDynamicContentItemVariants) |  | Gets the variants of a dynamic content item |
| [**getDynamicContentItems**](#_api_DEFAULT_method_getDynamicContentItems) |  | Gets all the dynamic content items |
| [**getForum**](#_api_DEFAULT_method_getForum) |  | Gets a forum |
| [**getForums**](#_api_DEFAULT_method_getForums) |  | Gets all the forums, or the forums of a category |
| [**getGroup**](#_api_DEFAULT_method_getGroup) |  | Gets a group |
| [**getGroupMembership**](#_api_DEFAULT_method_getGroupMembership) |  | Gets a group membership |
| [**getGroupMembershipByUser**](#_api_DEFAULT_method_getGroupMembershipByUser) |  | Gets the group memberships of a user |
| [**getGroupMemberships**](#_api_DEFAULT_method_getGroupMemberships) |  | Gets all the group memberships, or the memberships of a group |
| [**getGroupOrganization**](#_api_DEFAULT_method_getGroupOrganization) |  | Gets an organization membership of a user |
| [**getGroupUsers**](#_api_DEFAULT_method_getGroupUsers) |  | Gets the users of a group |
| [**getGroups**](#_api_DEFAULT_method_getGroups) |  | Gets all the groups |
| [**getHelpCenterLocales**](#_api_DEFAULT_method_getHelpCenterLocales) |  | Gets the locales enabled in the Help Center; deprecated in the SDK, use listHelpCenterLocales instead |
| [**getHolidaysForSchedule**](#_api_DEFAULT_method_getHolidaysForSchedule) |  | Gets the holidays of a business hours schedule |
| [**getIncrementalTicketsResult**](#_api_DEFAULT_method_getIncrementalTicketsResult) |  | Exports the tickets changed since a given time with the older ticket export endpoint, and returns the JSON response as a Map; prefer getTicketsIncrementally |
| [**getJiraLinks**](#_api_DEFAULT_method_getJiraLinks) |  | Gets the links between Zendesk tickets and Jira issues |
| [**getJobStatus**](#_api_DEFAULT_method_getJobStatus) |  | Gets the current state of a background job, such as one started by createTickets |
| [**getJobStatusAsync**](#_api_DEFAULT_method_getJobStatusAsync) |  | Gets the current state of a background job, and returns a future of the job status |
| [**getJobStatuses**](#_api_DEFAULT_method_getJobStatuses) |  | Gets the current state of several background jobs |
| [**getJobStatusesAsync**](#_api_DEFAULT_method_getJobStatusesAsync) |  | Gets the current state of several background jobs, and returns a future of the job statuses |
| [**getLocales**](#_api_DEFAULT_method_getLocales) |  | Gets the translation locales available for the account |
| [**getMacro**](#_api_DEFAULT_method_getMacro) |  | Gets a macro |
| [**getMacros**](#_api_DEFAULT_method_getMacros) |  | Gets all the macros |
| [**getOpenRequests**](#_api_DEFAULT_method_getOpenRequests) |  | Gets the open requests of the authenticated user |
| [**getOrganization**](#_api_DEFAULT_method_getOrganization) |  | Gets an organization |
| [**getOrganizationFields**](#_api_DEFAULT_method_getOrganizationFields) |  | Gets the custom organization fields |
| [**getOrganizationMembership**](#_api_DEFAULT_method_getOrganizationMembership) |  | Gets an organization membership |
| [**getOrganizationMembershipByUser**](#_api_DEFAULT_method_getOrganizationMembershipByUser) |  | Gets the organization memberships of a user |
| [**getOrganizationMembershipForUser**](#_api_DEFAULT_method_getOrganizationMembershipForUser) |  | Gets an organization membership of a user |
| [**getOrganizationMemberships**](#_api_DEFAULT_method_getOrganizationMemberships) |  | Gets all the organization memberships |
| [**getOrganizationMembershipsForOrg**](#_api_DEFAULT_method_getOrganizationMembershipsForOrg) |  | Gets the memberships of an organization |
| [**getOrganizationMembershipsForUser**](#_api_DEFAULT_method_getOrganizationMembershipsForUser) |  | Gets the organization memberships of a user |
| [**getOrganizationRequests**](#_api_DEFAULT_method_getOrganizationRequests) |  | Gets the requests of an organization |
| [**getOrganizationTickets**](#_api_DEFAULT_method_getOrganizationTickets) |  | Gets the tickets of an organization |
| [**getOrganizationUsers**](#_api_DEFAULT_method_getOrganizationUsers) |  | Gets the users of an organization |
| [**getOrganizations**](#_api_DEFAULT_method_getOrganizations) |  | Gets all the organizations, or the organizations with the given IDs |
| [**getOrganizationsIncrementally**](#_api_DEFAULT_method_getOrganizationsIncrementally) |  | Gets the organizations changed since a given time |
| [**getPermissionGroup**](#_api_DEFAULT_method_getPermissionGroup) |  | Gets a Help Center permission group |
| [**getPermissionGroups**](#_api_DEFAULT_method_getPermissionGroups) |  | Gets all the Help Center permission groups |
| [**getRecentTickets**](#_api_DEFAULT_method_getRecentTickets) |  | Gets the tickets that the authenticated user viewed recently |
| [**getRequest**](#_api_DEFAULT_method_getRequest) |  | Gets a request |
| [**getRequestComment**](#_api_DEFAULT_method_getRequestComment) |  | Gets a comment of a request |
| [**getRequestComments**](#_api_DEFAULT_method_getRequestComments) |  | Gets the comments of a request |
| [**getRequests**](#_api_DEFAULT_method_getRequests) |  | Gets the requests of the authenticated user |
| [**getSatisfactionRating**](#_api_DEFAULT_method_getSatisfactionRating) |  | Gets a satisfaction rating |
| [**getSatisfactionRatings**](#_api_DEFAULT_method_getSatisfactionRatings) |  | Gets all the satisfaction ratings |
| [**getSchedule**](#_api_DEFAULT_method_getSchedule) |  | Gets a business hours schedule |
| [**getSchedules**](#_api_DEFAULT_method_getSchedules) |  | Gets all the business hours schedules |
| [**getSearchTicketResults**](#_api_DEFAULT_method_getSearchTicketResults) |  | Searches the tickets, and returns one page of results with the total count and the URL of the next page, as an Optional of a TicketPage |
| [**getSection**](#_api_DEFAULT_method_getSection) |  | Gets a Help Center section |
| [**getSectionSubscriptions**](#_api_DEFAULT_method_getSectionSubscriptions) |  | Gets the subscriptions to a Help Center section |
| [**getSectionTranslations**](#_api_DEFAULT_method_getSectionTranslations) |  | Gets the translations of a Help Center section |
| [**getSections**](#_api_DEFAULT_method_getSections) |  | Gets the Help Center sections: all of them, or those of a category or a user segment |
| [**getSolvedRequests**](#_api_DEFAULT_method_getSolvedRequests) |  | Gets the solved requests of the authenticated user |
| [**getSuspendedTickets**](#_api_DEFAULT_method_getSuspendedTickets) |  | Gets the suspended tickets |
| [**getTarget**](#_api_DEFAULT_method_getTarget) |  | Gets a target |
| [**getTargets**](#_api_DEFAULT_method_getTargets) |  | Gets all the targets; Zendesk no longer supports URL and branded targets since October 2024, only email targets |
| [**getTicket**](#_api_DEFAULT_method_getTicket) |  | Gets a ticket |
| [**getTicketAudit**](#_api_DEFAULT_method_getTicketAudit) |  | Gets an audit of a ticket |
| [**getTicketAudits**](#_api_DEFAULT_method_getTicketAudits) |  | Gets the audits of a ticket, which record the changes of the ticket |
| [**getTicketCollaborators**](#_api_DEFAULT_method_getTicketCollaborators) |  | Gets the users CC’d on a ticket |
| [**getTicketComments**](#_api_DEFAULT_method_getTicketComments) |  | Gets the comments of a ticket |
| [**getTicketField**](#_api_DEFAULT_method_getTicketField) |  | Gets a ticket field |
| [**getTicketFields**](#_api_DEFAULT_method_getTicketFields) |  | Gets all the ticket fields |
| [**getTicketForm**](#_api_DEFAULT_method_getTicketForm) |  | Gets a ticket form |
| [**getTicketForms**](#_api_DEFAULT_method_getTicketForms) |  | Gets all the ticket forms |
| [**getTicketFromSearchWithExport**](#_api_DEFAULT_method_getTicketFromSearchWithExport) |  | Searches the tickets with the export search, which is not limited to 1000 results |
| [**getTicketIncidents**](#_api_DEFAULT_method_getTicketIncidents) |  | Gets the incidents linked to a problem ticket |
| [**getTicketMetric**](#_api_DEFAULT_method_getTicketMetric) |  | Gets a ticket metric |
| [**getTicketMetricByTicket**](#_api_DEFAULT_method_getTicketMetricByTicket) |  | Gets the metrics of a ticket |
| [**getTicketMetrics**](#_api_DEFAULT_method_getTicketMetrics) |  | Gets the metrics of all the tickets |
| [**getTickets**](#_api_DEFAULT_method_getTickets) |  | Gets all the tickets, or the tickets with the given IDs |
| [**getTicketsByExternalId**](#_api_DEFAULT_method_getTicketsByExternalId) |  | Gets the tickets with an external ID |
| [**getTicketsCount**](#_api_DEFAULT_method_getTicketsCount) |  | Gets the approximate number of tickets |
| [**getTicketsCountForOrganization**](#_api_DEFAULT_method_getTicketsCountForOrganization) |  | Gets the approximate number of tickets of an organization |
| [**getTicketsFromSearch**](#_api_DEFAULT_method_getTicketsFromSearch) |  | Searches the tickets, up to 1000 results; use getTicketFromSearchWithExport for more |
| [**getTicketsIncrementally**](#_api_DEFAULT_method_getTicketsIncrementally) |  | Gets the tickets changed since a given time; the overload with endTime is deprecated in the SDK |
| [**getTimeZones**](#_api_DEFAULT_method_getTimeZones) |  | Gets the time zones available for the account |
| [**getTopic**](#_api_DEFAULT_method_getTopic) |  | Gets a forum topic |
| [**getTopics**](#_api_DEFAULT_method_getTopics) |  | Gets topics: all the forum topics, those of a forum or with the given IDs, or the community topics of a user segment |
| [**getTopicsByUser**](#_api_DEFAULT_method_getTopicsByUser) |  | Gets the forum topics of a user |
| [**getTrigger**](#_api_DEFAULT_method_getTrigger) |  | Gets a ticket trigger |
| [**getTriggers**](#_api_DEFAULT_method_getTriggers) |  | Gets the ticket triggers |
| [**getTwitterMonitors**](#_api_DEFAULT_method_getTwitterMonitors) |  | Gets the monitored X (formerly Twitter) handles |
| [**getUser**](#_api_DEFAULT_method_getUser) |  | Gets a user |
| [**getUserCCDTickets**](#_api_DEFAULT_method_getUserCCDTickets) |  | Gets the tickets on which a user is CC’d |
| [**getUserFields**](#_api_DEFAULT_method_getUserFields) |  | Gets the custom user fields |
| [**getUserIdentities**](#_api_DEFAULT_method_getUserIdentities) |  | Gets the identities of a user, such as email addresses and phone numbers |
| [**getUserIdentity**](#_api_DEFAULT_method_getUserIdentity) |  | Gets an identity of a user |
| [**getUserRelatedInfo**](#_api_DEFAULT_method_getUserRelatedInfo) |  | Gets information related to a user, such as the numbers of tickets the user requested, is assigned or is CC’d on |
| [**getUserRequestedTickets**](#_api_DEFAULT_method_getUserRequestedTickets) |  | Gets the tickets requested by a user |
| [**getUserRequests**](#_api_DEFAULT_method_getUserRequests) |  | Gets the requests of a user |
| [**getUserSegment**](#_api_DEFAULT_method_getUserSegment) |  | Gets a Help Center user segment |
| [**getUserSegments**](#_api_DEFAULT_method_getUserSegments) |  | Gets all the Help Center user segments, or the user segments that a user belongs to |
| [**getUserSegmentsApplicable**](#_api_DEFAULT_method_getUserSegmentsApplicable) |  | Gets the Help Center user segments that apply to the current Guide plan of the account |
| [**getUserSubscriptions**](#_api_DEFAULT_method_getUserSubscriptions) |  | Gets the Help Center subscriptions of a user |
| [**getUsers**](#_api_DEFAULT_method_getUsers) |  | Gets all the users, or the users with the given IDs |
| [**getUsersByExternalIds**](#_api_DEFAULT_method_getUsersByExternalIds) |  | Gets the users with the given external IDs |
| [**getUsersByRole**](#_api_DEFAULT_method_getUsersByRole) |  | Gets the users with any of the given roles |
| [**getUsersIncrementally**](#_api_DEFAULT_method_getUsersIncrementally) |  | Gets the users changed since a given time |
| [**getView**](#_api_DEFAULT_method_getView) |  | Gets the tickets of a view |
| [**getViews**](#_api_DEFAULT_method_getViews) |  | Gets all the views |
| [**importTicket**](#_api_DEFAULT_method_importTicket) |  | Imports a ticket, with its comments and its original timestamps, without running triggers |
| [**importTopic**](#_api_DEFAULT_method_importTopic) |  | Imports a forum topic |
| [**listHelpCenterLocales**](#_api_DEFAULT_method_listHelpCenterLocales) |  | Gets the locales enabled in the Help Center and its default locale |
| [**lookupOrganizationsByExternalId**](#_api_DEFAULT_method_lookupOrganizationsByExternalId) |  | Gets the organizations with an external ID |
| [**lookupUserByEmail**](#_api_DEFAULT_method_lookupUserByEmail) |  | Searches the users by email address |
| [**lookupUserByExternalId**](#_api_DEFAULT_method_lookupUserByExternalId) |  | Gets the users with an external ID |
| [**macrosShowChangesToTicket**](#_api_DEFAULT_method_macrosShowChangesToTicket) |  | Shows the changes a macro would make to a new ticket, without saving anything |
| [**macrosShowTicketAfterChanges**](#_api_DEFAULT_method_macrosShowTicketAfterChanges) |  | Shows a ticket as it would be after applying a macro, without saving the changes |
| [**makePrivateTicketAudit**](#_api_DEFAULT_method_makePrivateTicketAudit) |  | Makes the comment of an audit of a ticket private |
| [**markTicketAsSpam**](#_api_DEFAULT_method_markTicketAsSpam) |  | Marks a ticket as spam and suspends its requester |
| [**mergeUsers**](#_api_DEFAULT_method_mergeUsers) |  | Merges an end user into another end user, and returns the user that remains |
| [**notifyApp**](#_api_DEFAULT_method_notifyApp) |  | Sends a notification to an installed Zendesk app |
| [**permanentlyDeleteTicket**](#_api_DEFAULT_method_permanentlyDeleteTicket) |  | Permanently deletes a deleted ticket in a background job, and returns the job status; this cannot be undone |
| [**permanentlyDeleteTickets**](#_api_DEFAULT_method_permanentlyDeleteTickets) |  | Permanently deletes deleted tickets in a background job, up to 100 per call, and returns the job status; this cannot be undone |
| [**permanentlyDeleteUser**](#_api_DEFAULT_method_permanentlyDeleteUser) |  | Permanently deletes a deleted user; this cannot be undone |
| [**queueCreateTicketAsync**](#_api_DEFAULT_method_queueCreateTicketAsync) |  | Creates a ticket in a background job of Zendesk, and returns a future of the job status |
| [**removeTagFromOrganisations**](#_api_DEFAULT_method_removeTagFromOrganisations) |  | Removes tags from an organization, and returns the remaining tags of the organization |
| [**removeTagFromTicket**](#_api_DEFAULT_method_removeTagFromTicket) |  | Removes tags from a ticket, and returns the remaining tags of the ticket |
| [**removeTagFromTopics**](#_api_DEFAULT_method_removeTagFromTopics) |  | Removes tags from a forum topic, and returns the remaining tags of the topic |
| [**requestVerifyUserIdentity**](#_api_DEFAULT_method_requestVerifyUserIdentity) |  | Sends a verification email to an email identity of a user |
| [**resetUserPassword**](#_api_DEFAULT_method_resetUserPassword) |  | Sets a new password for a user, as an admin |
| [**searchTriggers**](#_api_DEFAULT_method_searchTriggers) |  | Searches the ticket triggers by title |
| [**setGroupMembershipAsDefault**](#_api_DEFAULT_method_setGroupMembershipAsDefault) |  | Makes a group membership the default group of the agent |
| [**setOrganizationMembershipAsDefault**](#_api_DEFAULT_method_setOrganizationMembershipAsDefault) |  | Makes an organization membership the default organization of the user |
| [**setTagOnOrganisations**](#_api_DEFAULT_method_setTagOnOrganisations) |  | Sets the tags of an organization, replacing all its tags |
| [**setTagOnTicket**](#_api_DEFAULT_method_setTagOnTicket) |  | Sets the tags of a ticket, replacing all its tags |
| [**setTagOnTopics**](#_api_DEFAULT_method_setTagOnTopics) |  | Sets the tags of a forum topic, replacing all its tags |
| [**setUserPrimaryIdentity**](#_api_DEFAULT_method_setUserPrimaryIdentity) |  | Makes an identity the primary identity of a user, and returns all the identities of the user |
| [**showArticleTranslation**](#_api_DEFAULT_method_showArticleTranslation) |  | Gets the translation of a Help Center article in a locale |
| [**showCategoryTranslation**](#_api_DEFAULT_method_showCategoryTranslation) |  | Gets the translation of a Help Center category in a locale |
| [**showSectionTranslation**](#_api_DEFAULT_method_showSectionTranslation) |  | Gets the translation of a Help Center section in a locale |
| [**suspendUser**](#_api_DEFAULT_method_suspendUser) |  | Suspends a user, who can then no longer sign in |
| [**trustTicketAudit**](#_api_DEFAULT_method_trustTicketAudit) |  | Marks an audit of a ticket as trusted; this endpoint is no longer in the Zendesk API reference and may fail |
| [**unassignOrganizationMembership**](#_api_DEFAULT_method_unassignOrganizationMembership) |  | Removes a user from an organization |
| [**unsuspendUser**](#_api_DEFAULT_method_unsuspendUser) |  | Lifts the suspension of a user |
| [**updateArticle**](#_api_DEFAULT_method_updateArticle) |  | Updates a Help Center article |
| [**updateArticleTranslation**](#_api_DEFAULT_method_updateArticleTranslation) |  | Updates the translation of a Help Center article in a locale |
| [**updateAutomation**](#_api_DEFAULT_method_updateAutomation) |  | Updates an automation |
| [**updateCategory**](#_api_DEFAULT_method_updateCategory) |  | Updates a Help Center category |
| [**updateCategoryTranslation**](#_api_DEFAULT_method_updateCategoryTranslation) |  | Updates the translation of a Help Center category in a locale |
| [**updateContentTag**](#_api_DEFAULT_method_updateContentTag) |  | Updates a Help Center content tag |
| [**updateDynamicContentItem**](#_api_DEFAULT_method_updateDynamicContentItem) |  | Updates a dynamic content item |
| [**updateDynamicContentItemVariant**](#_api_DEFAULT_method_updateDynamicContentItemVariant) |  | Updates a variant of a dynamic content item |
| [**updateForum**](#_api_DEFAULT_method_updateForum) |  | Updates a forum |
| [**updateGroup**](#_api_DEFAULT_method_updateGroup) |  | Updates a group |
| [**updateInstallation**](#_api_DEFAULT_method_updateInstallation) |  | Updates the installation of a Zendesk app, such as its settings |
| [**updateMacro**](#_api_DEFAULT_method_updateMacro) |  | Updates a macro |
| [**updateOrganization**](#_api_DEFAULT_method_updateOrganization) |  | Updates an organization |
| [**updateOrganizations**](#_api_DEFAULT_method_updateOrganizations) |  | Updates organizations in a background job, and returns the job status |
| [**updateOrganizationsAsync**](#_api_DEFAULT_method_updateOrganizationsAsync) |  | Updates organizations in a background job, and returns a future of the job status |
| [**updatePermissionGroup**](#_api_DEFAULT_method_updatePermissionGroup) |  | Updates a Help Center permission group |
| [**updateRequest**](#_api_DEFAULT_method_updateRequest) |  | Updates a request, such as adding a comment as the end user |
| [**updateSection**](#_api_DEFAULT_method_updateSection) |  | Updates a Help Center section |
| [**updateSectionTranslation**](#_api_DEFAULT_method_updateSectionTranslation) |  | Updates the translation of a Help Center section in a locale |
| [**updateTicket**](#_api_DEFAULT_method_updateTicket) |  | Updates a ticket |
| [**updateTicketField**](#_api_DEFAULT_method_updateTicketField) |  | Updates a ticket field |
| [**updateTicketForm**](#_api_DEFAULT_method_updateTicketForm) |  | Updates a ticket form |
| [**updateTickets**](#_api_DEFAULT_method_updateTickets) |  | Updates tickets in a background job, up to 100 per call, and returns the job status |
| [**updateTicketsAsync**](#_api_DEFAULT_method_updateTicketsAsync) |  | Updates tickets in a background job, up to 100 per call, and returns a future of the job status |
| [**updateTopic**](#_api_DEFAULT_method_updateTopic) |  | Updates a forum topic |
| [**updateTrigger**](#_api_DEFAULT_method_updateTrigger) |  | Updates a ticket trigger |
| [**updateUser**](#_api_DEFAULT_method_updateUser) |  | Updates a user |
| [**updateUserIdentity**](#_api_DEFAULT_method_updateUserIdentity) |  | Updates an identity of a user |
| [**updateUserSegment**](#_api_DEFAULT_method_updateUserSegment) |  | Updates a Help Center user segment |
| [**updateUsers**](#_api_DEFAULT_method_updateUsers) |  | Updates users in a background job, and returns the job status |
| [**updateUsersAsync**](#_api_DEFAULT_method_updateUsersAsync) |  | Updates users in a background job, and returns a future of the job status |
| [**verifyUserIdentity**](#_api_DEFAULT_method_verifyUserIdentity) |  | Marks an identity of a user as verified |
| [**warmUp**](#_api_DEFAULT_method_warmUp) |  | Asks the OAuth token provider of the client for a token up front; does nothing for the client that the component builds from its options, only for a custom zendesk client with a token provider |

#### Method addTagToOrganisations

Signatures:

-   java.util.List<String> addTagToOrganisations(long id, String\[\] tags);
    

The zendesk/addTagToOrganisations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |
| **tags** | The tags to add | String\[\] |

#### Method addTagToTicket

Signatures:

-   java.util.List<String> addTagToTicket(long id, String\[\] tags);
    

The zendesk/addTagToTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **tags** | The tags to add | String\[\] |

#### Method addTagToTopics

Signatures:

-   java.util.List<String> addTagToTopics(long id, String\[\] tags);
    

The zendesk/addTagToTopics API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the topic | Long |
| **tags** | The tags to add | String\[\] |

#### Method associateAttachmentsToArticle

Signatures:

-   void associateAttachmentsToArticle(String idArticle, java.util.List<org.zendesk.client.v2.model.Attachment> attachments);
    

The zendesk/associateAttachmentsToArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **attachments** | The attachments, uploaded before as article attachments that are not associated with an article; only their IDs are used | List |
| **idArticle** | The ID of the article | String |

#### Method changeUserPassword

Signatures:

-   void changeUserPassword(org.zendesk.client.v2.model.User user, String oldPassword, String newPassword);
    

The zendesk/changeUserPassword API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **newPassword** | The new password | String |
| **oldPassword** | The current password of the user | String |
| **user** | The user; only its ID is used | User |

#### Method createArticle

Signatures:

-   org.zendesk.client.v2.model.hc.Article createArticle(org.zendesk.client.v2.model.hc.Article article);
    
-   org.zendesk.client.v2.model.hc.Article createArticle(org.zendesk.client.v2.model.hc.Article article, boolean notifySubscribers);
    

The zendesk/createArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **article** | The article to create, with the ID of its section | Article |
| **notifySubscribers** | Whether Zendesk sends email notifications about the new article to the subscribers of the section | Boolean |

#### Method createArticleTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation createArticleTranslation(Long articleId, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/createArticleTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId** | The ID of the article | Long |
| **translation** | The translation to create, with its locale, title and body | Translation |

#### Method createAutomation

Signatures:

-   org.zendesk.client.v2.model.Automation createAutomation(org.zendesk.client.v2.model.Automation automation);
    

The zendesk/createAutomation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **automation** | The automation to create | Automation |

#### Method createCategory

Signatures:

-   org.zendesk.client.v2.model.hc.Category createCategory(org.zendesk.client.v2.model.hc.Category category);
    

The zendesk/createCategory API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category** | The category to create | Category |

#### Method createCategoryTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation createCategoryTranslation(Long categoryId, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/createCategoryTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **categoryId** | The ID of the category | Long |
| **translation** | The translation to create, with its locale and title | Translation |

#### Method createComment

Signatures:

-   org.zendesk.client.v2.model.Ticket createComment(long ticketId, org.zendesk.client.v2.model.Comment comment);
    

The zendesk/createComment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **comment** | The comment to add | Comment |
| **ticketId** | The ID of the ticket | Long |

#### Method createContentTag

Signatures:

-   org.zendesk.client.v2.model.hc.ContentTag createContentTag(org.zendesk.client.v2.model.hc.ContentTag contentTag);
    

The zendesk/createContentTag API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentTag** | The content tag to create | ContentTag |

#### Method createDynamicContentItem

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItem createDynamicContentItem(org.zendesk.client.v2.model.dynamic.DynamicContentItem item);
    

The zendesk/createDynamicContentItem API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **item** | The dynamic content item to create, with its variants | DynamicContentItem |

#### Method createDynamicContentItemVariant

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant createDynamicContentItemVariant(Long itemId, org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant variant);
    

The zendesk/createDynamicContentItemVariant API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **itemId** | The ID of the dynamic content item | Long |
| **variant** | The variant to create | DynamicContentItemVariant |

#### Method createForum

Signatures:

-   org.zendesk.client.v2.model.Forum createForum(org.zendesk.client.v2.model.Forum forum);
    

The zendesk/createForum API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **forum** | The forum to create | Forum |

#### Method createGroup

Signatures:

-   org.zendesk.client.v2.model.Group createGroup(org.zendesk.client.v2.model.Group group);
    

The zendesk/createGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group** | The group to create | Group |

#### Method createGroupMembership

Signatures:

-   org.zendesk.client.v2.model.GroupMembership createGroupMembership(long user\_id, org.zendesk.client.v2.model.GroupMembership groupMembership);
    
-   org.zendesk.client.v2.model.GroupMembership createGroupMembership(org.zendesk.client.v2.model.GroupMembership groupMembership);
    

The zendesk/createGroupMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **groupMembership** | The group membership to create, with the IDs of the user and the group | GroupMembership |
| **user\_id** | The ID of the agent to add to the group | Long |

#### Method createMacro

Signatures:

-   org.zendesk.client.v2.model.Macro createMacro(org.zendesk.client.v2.model.Macro macro);
    

The zendesk/createMacro API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **macro** | The macro to create | Macro |

#### Method createOrUpdateOrganization

Signatures:

-   org.zendesk.client.v2.model.Organization createOrUpdateOrganization(org.zendesk.client.v2.model.Organization organization);
    

The zendesk/createOrUpdateOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization** | The organization to create or update | Organization |

#### Method createOrUpdateUser

Signatures:

-   org.zendesk.client.v2.model.User createOrUpdateUser(org.zendesk.client.v2.model.User user);
    

The zendesk/createOrUpdateUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user** | The user to create or update | User |

#### Method createOrUpdateUsers

Signatures:

-   org.zendesk.client.v2.model.JobStatus createOrUpdateUsers(java.util.List<org.zendesk.client.v2.model.User> usersList);
    
-   org.zendesk.client.v2.model.JobStatus createOrUpdateUsers(org.zendesk.client.v2.model.User\[\] users);
    

The zendesk/createOrUpdateUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **users** | The users to create or update | User\[\] |
| **usersList** | The users to create or update | List |

#### Method createOrUpdateUsersAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> createOrUpdateUsersAsync(java.util.List<org.zendesk.client.v2.model.User> usersList);
    

The zendesk/createOrUpdateUsersAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **usersList** | The users to create or update | List |

#### Method createOrganization

Signatures:

-   org.zendesk.client.v2.model.Organization createOrganization(org.zendesk.client.v2.model.Organization organization);
    

The zendesk/createOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization** | The organization to create | Organization |

#### Method createOrganizationMembership

Signatures:

-   org.zendesk.client.v2.model.OrganizationMembership createOrganizationMembership(long user\_id, org.zendesk.client.v2.model.OrganizationMembership organizationMembership);
    
-   org.zendesk.client.v2.model.OrganizationMembership createOrganizationMembership(org.zendesk.client.v2.model.OrganizationMembership organizationMembership);
    

The zendesk/createOrganizationMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationMembership** | The organization membership to create, with the IDs of the user and the organization | OrganizationMembership |
| **user\_id** | The ID of the user to add to the organization | Long |

#### Method createOrganizationMemberships

Signatures:

-   org.zendesk.client.v2.model.JobStatus createOrganizationMemberships(java.util.List<org.zendesk.client.v2.model.OrganizationMembership> organizationMembershipList);
    
-   org.zendesk.client.v2.model.JobStatus createOrganizationMemberships(org.zendesk.client.v2.model.OrganizationMembership\[\] organizationMemberships);
    

The zendesk/createOrganizationMemberships API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationMembershipList** | The organization memberships to create | List |
| **organizationMemberships** | The organization memberships to create | OrganizationMembership\[\] |

#### Method createOrganizationMembershipsAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> createOrganizationMembershipsAsync(java.util.List<org.zendesk.client.v2.model.OrganizationMembership> organizationMembershipList);
    

The zendesk/createOrganizationMembershipsAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationMembershipList** | The organization memberships to create | List |

#### Method createOrganizations

Signatures:

-   org.zendesk.client.v2.model.JobStatus createOrganizations(java.util.List<org.zendesk.client.v2.model.Organization> organizationList);
    
-   org.zendesk.client.v2.model.JobStatus createOrganizations(org.zendesk.client.v2.model.Organization\[\] organizations);
    

The zendesk/createOrganizations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationList** | The organizations to create | List |
| **organizations** | The organizations to create | Organization\[\] |

#### Method createOrganizationsAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> createOrganizationsAsync(java.util.List<org.zendesk.client.v2.model.Organization> organizationList);
    

The zendesk/createOrganizationsAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationList** | The organizations to create | List |

#### Method createPermissionGroup

Signatures:

-   org.zendesk.client.v2.model.hc.PermissionGroup createPermissionGroup(org.zendesk.client.v2.model.hc.PermissionGroup permissionGroup);
    

The zendesk/createPermissionGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **permissionGroup** | The permission group to create | PermissionGroup |

#### Method createRequest

Signatures:

-   org.zendesk.client.v2.model.Request createRequest(org.zendesk.client.v2.model.Request request);
    

The zendesk/createRequest API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request to create | Request |

#### Method createSatisfactionRating

Signatures:

-   org.zendesk.client.v2.model.SatisfactionRating createSatisfactionRating(long ticketId, org.zendesk.client.v2.model.SatisfactionRating satisfactionRating);
    
-   org.zendesk.client.v2.model.SatisfactionRating createSatisfactionRating(org.zendesk.client.v2.model.Ticket ticket, org.zendesk.client.v2.model.SatisfactionRating satisfactionRating);
    

The zendesk/createSatisfactionRating API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **satisfactionRating** | The satisfaction rating to create, with its score and comment | SatisfactionRating |
| **ticket** | The ticket; only its ID is used | Ticket |
| **ticketId** | The ID of the ticket | Long |

#### Method createSection

Signatures:

-   org.zendesk.client.v2.model.hc.Section createSection(org.zendesk.client.v2.model.hc.Section section);
    

The zendesk/createSection API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **section** | The section to create, with the ID of its category | Section |

#### Method createSectionTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation createSectionTranslation(Long sectionId, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/createSectionTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **sectionId** | The ID of the section | Long |
| **translation** | The translation to create, with its locale and title | Translation |

#### Method createTarget

Signatures:

-   org.zendesk.client.v2.model.targets.Target createTarget(org.zendesk.client.v2.model.targets.Target target);
    

The zendesk/createTarget API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **target** | The target to create | Target |

#### Method createTicket

Signatures:

-   org.zendesk.client.v2.model.Ticket createTicket(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/createTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticket** | The ticket to create | Ticket |

#### Method createTicketAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.Ticket> createTicketAsync(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/createTicketAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticket** | The ticket to create | Ticket |

#### Method createTicketField

Signatures:

-   org.zendesk.client.v2.model.Field createTicketField(org.zendesk.client.v2.model.Field field);
    

The zendesk/createTicketField API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **field** | The ticket field to create | Field |

#### Method createTicketForm

Signatures:

-   org.zendesk.client.v2.model.TicketForm createTicketForm(org.zendesk.client.v2.model.TicketForm ticketForm);
    

The zendesk/createTicketForm API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketForm** | The ticket form to create | TicketForm |

#### Method createTicketFromTweet

Signatures:

-   org.zendesk.client.v2.model.Ticket createTicketFromTweet(long tweetId, long monitorId);
    

The zendesk/createTicketFromTweet API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **monitorId** | The ID of the monitored X handle that received the tweet | Long |
| **tweetId** | The ID of the tweet to create the ticket from | Long |

#### Method createTicketIdempotent

Signatures:

-   org.zendesk.client.v2.model.IdempotentResult<org.zendesk.client.v2.model.Ticket> createTicketIdempotent(org.zendesk.client.v2.model.Ticket ticket, String idempotencyKey);
    

The zendesk/createTicketIdempotent API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **idempotencyKey** | The idempotency key, sent as the Idempotency-Key header: a repeated request with the same key returns the ticket of the first request instead of creating another one | String |
| **ticket** | The ticket to create | Ticket |

#### Method createTicketIdempotentAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.IdempotentResult<org.zendesk.client.v2.model.Ticket>> createTicketIdempotentAsync(org.zendesk.client.v2.model.Ticket ticket, String idempotencyKey);
    

The zendesk/createTicketIdempotentAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **idempotencyKey** | The idempotency key, sent as the Idempotency-Key header: a repeated request with the same key returns the ticket of the first request instead of creating another one | String |
| **ticket** | The ticket to create | Ticket |

#### Method createTickets

Signatures:

-   org.zendesk.client.v2.model.JobStatus createTickets(java.util.List<org.zendesk.client.v2.model.Ticket> ticketList);
    
-   org.zendesk.client.v2.model.JobStatus createTickets(org.zendesk.client.v2.model.Ticket\[\] tickets);
    

The zendesk/createTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketList** | The tickets to create | List |
| **tickets** | The tickets to create | Ticket\[\] |

#### Method createTicketsAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> createTicketsAsync(java.util.List<org.zendesk.client.v2.model.Ticket> ticketList);
    

The zendesk/createTicketsAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketList** | The tickets to create | List |

#### Method createTopic

Signatures:

-   org.zendesk.client.v2.model.Topic createTopic(org.zendesk.client.v2.model.Topic topic);
    

The zendesk/createTopic API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **topic** | The topic to create | Topic |

#### Method createTrigger

Signatures:

-   org.zendesk.client.v2.model.Trigger createTrigger(org.zendesk.client.v2.model.Trigger trigger);
    

The zendesk/createTrigger API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **trigger** | The trigger to create | Trigger |

#### Method createUpload

Signatures:

-   org.zendesk.client.v2.model.Attachment.Upload createUpload(String fileName, String contentType, byte\[\] content);
    
-   org.zendesk.client.v2.model.Attachment.Upload createUpload(String fileName, byte\[\] content);
    
-   org.zendesk.client.v2.model.Attachment.Upload createUpload(String token, String fileName, String contentType, byte\[\] content);
    

The zendesk/createUpload API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The content of the file | byte\[\] |
| **contentType** | The media type of the file; application/binary when not set | String |
| **fileName** | The name of the file | String |
| **token** | The token of an earlier upload, to add this file to the same upload; a new upload is started when not set | String |

#### Method createUploadArticle

Signatures:

-   org.zendesk.client.v2.model.hc.ArticleAttachments createUploadArticle(long articleId0, java.io.File file);
    
-   org.zendesk.client.v2.model.hc.ArticleAttachments createUploadArticle(long articleId0, java.io.File file, boolean inline);
    

The zendesk/createUploadArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId0** | The ID of the article | Long |
| **file** | The file to upload | File |
| **inline** | Whether the file is an inline attachment, which the HTML body of the article can show, instead of an attachment listed with the article; false when not set | Boolean |

#### Method createUser

Signatures:

-   org.zendesk.client.v2.model.User createUser(org.zendesk.client.v2.model.User user);
    

The zendesk/createUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user** | The user to create | User |

#### Method createUserIdentity

Signatures:

-   org.zendesk.client.v2.model.Identity createUserIdentity(long userId, org.zendesk.client.v2.model.Identity identity);
    
-   org.zendesk.client.v2.model.Identity createUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/createUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity to add | Identity |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method createUserSegment

Signatures:

-   org.zendesk.client.v2.model.hc.UserSegment createUserSegment(org.zendesk.client.v2.model.hc.UserSegment userSegment);
    

The zendesk/createUserSegment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userSegment** | The user segment to create | UserSegment |

#### Method createUsers

Signatures:

-   org.zendesk.client.v2.model.JobStatus createUsers(java.util.List<org.zendesk.client.v2.model.User> userList);
    
-   org.zendesk.client.v2.model.JobStatus createUsers(org.zendesk.client.v2.model.User\[\] users);
    

The zendesk/createUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userList** | The users to create | List |
| **users** | The users to create | User\[\] |

#### Method createUsersAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> createUsersAsync(java.util.List<org.zendesk.client.v2.model.User> userList);
    

The zendesk/createUsersAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userList** | The users to create | List |

#### Method deleteArticle

Signatures:

-   void deleteArticle(org.zendesk.client.v2.model.hc.Article article);
    

The zendesk/deleteArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **article** | The article to delete; only its ID is used | Article |

#### Method deleteArticleAttachment

Signatures:

-   void deleteArticleAttachment(long id);
    
-   void deleteArticleAttachment(org.zendesk.client.v2.model.hc.ArticleAttachments articleAttachments);
    

The zendesk/deleteArticleAttachment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleAttachments** | The article attachment to delete; only its ID is used | ArticleAttachments |
| **id** | The ID of the article attachment | Long |

#### Method deleteAttachment

Signatures:

-   void deleteAttachment(long id);
    
-   void deleteAttachment(org.zendesk.client.v2.model.Attachment attachment);
    

The zendesk/deleteAttachment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **attachment** | The attachment; only its ID is used | Attachment |
| **id** | The ID of the attachment | Long |

#### Method deleteAutomation

Signatures:

-   void deleteAutomation(long automationId0);
    

The zendesk/deleteAutomation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **automationId0** | The ID of the automation | Long |

#### Method deleteCategory

Signatures:

-   void deleteCategory(org.zendesk.client.v2.model.hc.Category category);
    

The zendesk/deleteCategory API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category** | The category to delete; only its ID is used | Category |

#### Method deleteContentTag

Signatures:

-   void deleteContentTag(org.zendesk.client.v2.model.hc.ContentTag contentTag);
    

The zendesk/deleteContentTag API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentTag** | The content tag to delete; only its ID is used | ContentTag |

#### Method deleteDynamicContentItem

Signatures:

-   void deleteDynamicContentItem(org.zendesk.client.v2.model.dynamic.DynamicContentItem item);
    

The zendesk/deleteDynamicContentItem API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **item** | The dynamic content item to delete; only its ID is used | DynamicContentItem |

#### Method deleteDynamicContentItemVariant

Signatures:

-   void deleteDynamicContentItemVariant(Long itemId, org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant variant);
    

The zendesk/deleteDynamicContentItemVariant API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **itemId** | The ID of the dynamic content item | Long |
| **variant** | The variant to delete; only its ID is used | DynamicContentItemVariant |

#### Method deleteForum

Signatures:

-   void deleteForum(org.zendesk.client.v2.model.Forum forum);
    

The zendesk/deleteForum API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **forum** | The forum to delete; only its ID is used | Forum |

#### Method deleteGroup

Signatures:

-   void deleteGroup(long id);
    
-   void deleteGroup(org.zendesk.client.v2.model.Group group);
    

The zendesk/deleteGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group** | The group to delete; only its ID is used | Group |
| **id** | The ID of the group | Long |

#### Method deleteGroupMembership

Signatures:

-   void deleteGroupMembership(long id);
    
-   void deleteGroupMembership(long user\_id, long group\_membership\_id);
    
-   void deleteGroupMembership(long user\_id, org.zendesk.client.v2.model.GroupMembership groupMembership);
    
-   void deleteGroupMembership(org.zendesk.client.v2.model.GroupMembership groupMembership);
    

The zendesk/deleteGroupMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **groupMembership** | The group membership to delete; only its ID is used | GroupMembership |
| **group\_membership\_id** | The ID of the group membership | Long |
| **id** | The ID of the group membership | Long |
| **user\_id** | The ID of the user | Long |

#### Method deleteOrganization

Signatures:

-   void deleteOrganization(long id);
    
-   void deleteOrganization(org.zendesk.client.v2.model.Organization organization);
    

The zendesk/deleteOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |
| **organization** | The organization to delete; only its ID is used | Organization |

#### Method deleteOrganizationMembership

Signatures:

-   void deleteOrganizationMembership(long id);
    
-   void deleteOrganizationMembership(long user\_id, long organization\_membership\_id);
    
-   void deleteOrganizationMembership(long user\_id, org.zendesk.client.v2.model.OrganizationMembership organizationMembership);
    

The zendesk/deleteOrganizationMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization membership | Long |
| **organizationMembership** | The organization membership to delete; only its ID is used | OrganizationMembership |
| **organization\_membership\_id** | The ID of the organization membership | Long |
| **user\_id** | The ID of the user | Long |

#### Method deleteOrganizationMemberships

Signatures:

-   void deleteOrganizationMemberships(long id, long\[\] ids);
    

The zendesk/deleteOrganizationMemberships API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first organization membership to delete | Long |
| **ids** | The IDs of more organization memberships to delete | long\[\] |

#### Method deleteOrganizations

Signatures:

-   org.zendesk.client.v2.model.JobStatus deleteOrganizations(long\[\] ids);
    

The zendesk/deleteOrganizations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ids** | The IDs of the organizations to delete | long\[\] |

#### Method deletePermissionGroup

Signatures:

-   void deletePermissionGroup(long id);
    
-   void deletePermissionGroup(org.zendesk.client.v2.model.hc.PermissionGroup permissionGroup);
    

The zendesk/deletePermissionGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the permission group | Long |
| **permissionGroup** | The permission group to delete; only its ID is used | PermissionGroup |

#### Method deleteSection

Signatures:

-   void deleteSection(org.zendesk.client.v2.model.hc.Section section);
    

The zendesk/deleteSection API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **section** | The section to delete; only its ID is used | Section |

#### Method deleteSuspendedTicket

Signatures:

-   void deleteSuspendedTicket(long id);
    
-   void deleteSuspendedTicket(org.zendesk.client.v2.model.SuspendedTicket suspendedTicket);
    

The zendesk/deleteSuspendedTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the suspended ticket | Long |
| **suspendedTicket** | The suspended ticket to delete; only its ID is used | SuspendedTicket |

#### Method deleteTarget

Signatures:

-   void deleteTarget(long targetId);
    

The zendesk/deleteTarget API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **targetId** | The ID of the target | Long |

#### Method deleteTicket

Signatures:

-   void deleteTicket(long id);
    
-   void deleteTicket(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/deleteTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **ticket** | The ticket to delete; only its ID is used | Ticket |

#### Method deleteTicketField

Signatures:

-   void deleteTicketField(long id);
    
-   void deleteTicketField(org.zendesk.client.v2.model.Field field);
    

The zendesk/deleteTicketField API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **field** | The ticket field to delete; only its ID is used | Field |
| **id** | The ID of the ticket field | Long |

#### Method deleteTicketForm

Signatures:

-   void deleteTicketForm(long id);
    
-   void deleteTicketForm(org.zendesk.client.v2.model.TicketForm ticketForm);
    

The zendesk/deleteTicketForm API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket form | Long |
| **ticketForm** | The ticket form to delete; only its ID is used | TicketForm |

#### Method deleteTickets

Signatures:

-   org.zendesk.client.v2.model.JobStatus deleteTickets(long id, long\[\] ids);
    

The zendesk/deleteTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first ticket to delete | Long |
| **ids** | The IDs of more tickets to delete | long\[\] |

#### Method deleteTopic

Signatures:

-   void deleteTopic(org.zendesk.client.v2.model.Topic topic);
    

The zendesk/deleteTopic API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **topic** | The topic to delete; only its ID is used | Topic |

#### Method deleteTranslation

Signatures:

-   void deleteTranslation(Long translationId);
    
-   void deleteTranslation(org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/deleteTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **translation** | The translation to delete; only its ID is used | Translation |
| **translationId** | The ID of the translation | Long |

#### Method deleteTrigger

Signatures:

-   void deleteTrigger(long triggerId);
    

The zendesk/deleteTrigger API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **triggerId** | The ID of the trigger | Long |

#### Method deleteUpload

Signatures:

-   void deleteUpload(String token);
    
-   void deleteUpload(org.zendesk.client.v2.model.Attachment.Upload upload);
    

The zendesk/deleteUpload API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **token** | The token of the upload | String |
| **upload** | The upload to delete; only its token is used | Upload |

#### Method deleteUser

Signatures:

-   void deleteUser(long id);
    
-   void deleteUser(org.zendesk.client.v2.model.User user);
    

The zendesk/deleteUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |
| **user** | The user; only its ID is used | User |

#### Method deleteUserIdentity

Signatures:

-   void deleteUserIdentity(long userId, long identityId);
    
-   void deleteUserIdentity(org.zendesk.client.v2.model.User user, long identityId);
    
-   void deleteUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/deleteUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity of the user; only its ID is used | Identity |
| **identityId** | The ID of the identity of the user | Long |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method deleteUserSegment

Signatures:

-   void deleteUserSegment(long id);
    
-   void deleteUserSegment(org.zendesk.client.v2.model.hc.UserSegment userSegment);
    

The zendesk/deleteUserSegment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user segment | Long |
| **userSegment** | The user segment to delete; only its ID is used | UserSegment |

#### Method deleteUsers

Signatures:

-   org.zendesk.client.v2.model.JobStatus deleteUsers(long\[\] ids);
    

The zendesk/deleteUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ids** | The IDs of the users to delete | long\[\] |

#### Method downloadAttachment

Signatures:

-   java.nio.file.Path downloadAttachment(long attachmentId, java.nio.file.Path destination);
    
-   java.nio.file.Path downloadAttachment(org.zendesk.client.v2.model.Attachment attachment, java.nio.file.Path destination);
    

The zendesk/downloadAttachment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **attachment** | The attachment; only its ID is used, and its details are fetched again to get the URL of the content | Attachment |
| **attachmentId** | The ID of the attachment | Long |
| **destination** | The local file to write the content to; an existing file is overwritten and missing parent directories are created | Path |

#### Method executeView

Signatures:

-   java.util.Optional<org.zendesk.client.v2.model.views.ExecutedViewPage<V>> executeView(long id, Class<org.zendesk.client.v2.model.views.ViewRow> clazz);
    

The zendesk/executeView API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **clazz** | The class to read each row of the view into: ViewRow or a subclass of it | Class |
| **id** | The ID of the view | Long |

#### Method getActiveTriggers

Signatures:

-   Iterable<org.zendesk.client.v2.model.Trigger> getActiveTriggers();
    

The zendesk/getActiveTriggers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getArticle

Signatures:

-   org.zendesk.client.v2.model.hc.Article getArticle(long id);
    

The zendesk/getArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the article | Long |

#### Method getArticleFromSearch

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticleFromSearch(String searchTerm);
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticleFromSearch(String searchTerm, Long sectionId);
    

The zendesk/getArticleFromSearch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **searchTerm** | The text to search for | String |
| **sectionId** | The ID of the section to search in | Long |

#### Method getArticleSubscriptions

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getArticleSubscriptions(Long articleId);
    
-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getArticleSubscriptions(Long articleId, String locale);
    

The zendesk/getArticleSubscriptions API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId** | The ID of the article | Long |
| **locale** | The locale of the article, such as en-us | String |

#### Method getArticleTranslations

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Translation> getArticleTranslations(Long articleId);
    

The zendesk/getArticleTranslations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId** | The ID of the article | Long |

#### Method getArticles

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles();
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles(String locale);
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles(org.zendesk.client.v2.model.hc.Category category);
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles(org.zendesk.client.v2.model.hc.Category category, String locale);
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles(org.zendesk.client.v2.model.hc.Section section);
    
-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticles(org.zendesk.client.v2.model.hc.Section section, String locale);
    

The zendesk/getArticles API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category** | The category whose articles to get; only its ID is used | Category |
| **locale** | The locale of the articles to get, such as en-us | String |
| **section** | The section whose articles to get; only its ID is used | Section |

#### Method getArticlesFromAllLabels

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticlesFromAllLabels(java.util.List<String> labels);
    

The zendesk/getArticlesFromAllLabels API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **labels** | The labels that the articles must all have, up to 10 | List |

#### Method getArticlesFromAnyLabels

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticlesFromAnyLabels(java.util.List<String> labels);
    

The zendesk/getArticlesFromAnyLabels API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **labels** | The labels to search the articles by | List |

#### Method getArticlesFromPage

Signatures:

-   java.util.List<org.zendesk.client.v2.model.hc.Article> getArticlesFromPage(int page);
    

The zendesk/getArticlesFromPage API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **page** | The number of the page, starting at 1 | Integer |

#### Method getArticlesIncrementally

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Article> getArticlesIncrementally(java.util.Date startTime);
    

The zendesk/getArticlesIncrementally API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **startTime** | The time to start the export from: only the items changed since then are returned | Date |

#### Method getAssignableGroupMemberships

Signatures:

-   Iterable<org.zendesk.client.v2.model.GroupMembership> getAssignableGroupMemberships();
    
-   Iterable<org.zendesk.client.v2.model.GroupMembership> getAssignableGroupMemberships(long group\_id);
    

The zendesk/getAssignableGroupMemberships API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group\_id** | The ID of the group | Long |

#### Method getAssignableGroups

Signatures:

-   Iterable<org.zendesk.client.v2.model.Group> getAssignableGroups();
    

The zendesk/getAssignableGroups API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getAssignedTicketsCountForUser

Signatures:

-   org.zendesk.client.v2.model.TicketCount getAssignedTicketsCountForUser(long id);
    

The zendesk/getAssignedTicketsCountForUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method getAttachment

Signatures:

-   org.zendesk.client.v2.model.Attachment getAttachment(long id);
    
-   org.zendesk.client.v2.model.Attachment getAttachment(org.zendesk.client.v2.model.Attachment attachment);
    

The zendesk/getAttachment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **attachment** | The attachment; only its ID is used | Attachment |
| **id** | The ID of the attachment | Long |

#### Method getAttachmentsFromArticle

Signatures:

-   java.util.List<org.zendesk.client.v2.model.hc.ArticleAttachments> getAttachmentsFromArticle(Long articleId);
    

The zendesk/getAttachmentsFromArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId** | The ID of the article | Long |

#### Method getAuthenticatedUser

Signatures:

-   org.zendesk.client.v2.model.User getAuthenticatedUser();
    

The zendesk/getAuthenticatedUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getAutoCompleteOrganizations

Signatures:

-   Iterable<org.zendesk.client.v2.model.Organization> getAutoCompleteOrganizations(String name);
    

The zendesk/getAutoCompleteOrganizations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **name** | The start of the organization name, at least 2 characters | String |

#### Method getAutomation

Signatures:

-   org.zendesk.client.v2.model.Automation getAutomation(long id);
    

The zendesk/getAutomation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the automation | Long |

#### Method getAutomations

Signatures:

-   Iterable<org.zendesk.client.v2.model.Automation> getAutomations();
    

The zendesk/getAutomations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getBrands

Signatures:

-   Iterable<org.zendesk.client.v2.model.Brand> getBrands();
    

The zendesk/getBrands API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getCCRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getCCRequests();
    

The zendesk/getCCRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getCategories

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Category> getCategories();
    

The zendesk/getCategories API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getCategory

Signatures:

-   org.zendesk.client.v2.model.hc.Category getCategory(long id);
    

The zendesk/getCategory API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the category | Long |

#### Method getCategoryTranslations

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Translation> getCategoryTranslations(Long categoryId);
    

The zendesk/getCategoryTranslations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **categoryId** | The ID of the category | Long |

#### Method getCcdTicketsCountForUser

Signatures:

-   org.zendesk.client.v2.model.TicketCount getCcdTicketsCountForUser(long id);
    

The zendesk/getCcdTicketsCountForUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method getComplianceDeletionStatuses

Signatures:

-   Iterable<org.zendesk.client.v2.model.ComplianceDeletionStatus> getComplianceDeletionStatuses(long userId);
    

The zendesk/getComplianceDeletionStatuses API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The ID of the user | Long |

#### Method getContentTag

Signatures:

-   org.zendesk.client.v2.model.hc.ContentTag getContentTag(String contentTagId);
    

The zendesk/getContentTag API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentTagId** | The ID of the content tag | String |

#### Method getContentTags

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.ContentTag> getContentTags();
    
-   Iterable<org.zendesk.client.v2.model.hc.ContentTag> getContentTags(int pageSize);
    
-   Iterable<org.zendesk.client.v2.model.hc.ContentTag> getContentTags(int pageSize, String namePrefix);
    

The zendesk/getContentTags API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **namePrefix** | Only the content tags whose names start with this prefix are returned | String |
| **pageSize** | The number of content tags per page; 10 when not set | Integer |

#### Method getCurrentUser

Signatures:

-   org.zendesk.client.v2.model.User getCurrentUser();
    

The zendesk/getCurrentUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getCustomAgentRoles

Signatures:

-   Iterable<org.zendesk.client.v2.model.AgentRole> getCustomAgentRoles();
    

The zendesk/getCustomAgentRoles API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getCustomTicketStatuses

Signatures:

-   Iterable<org.zendesk.client.v2.model.CustomTicketStatus> getCustomTicketStatuses();
    

The zendesk/getCustomTicketStatuses API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getDeletedTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.DeletedTicket> getDeletedTickets();
    
-   Iterable<org.zendesk.client.v2.model.DeletedTicket> getDeletedTickets(String sortBy, org.zendesk.client.v2.model.SortOrder sortOrder);
    

The zendesk/getDeletedTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **sortBy** | The field to sort by: id, subject, deleted\_at, created\_at, updated\_at, status, requester, requester.name, group, assignee or assignee.name | String |
| **sortOrder** | The sort order, ASCENDING or DESCENDING | SortOrder |

#### Method getDynamicContentItem

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItem getDynamicContentItem(long id);
    

The zendesk/getDynamicContentItem API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the dynamic content item | Long |

#### Method getDynamicContentItemVariant

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant getDynamicContentItemVariant(Long itemId, long id);
    

The zendesk/getDynamicContentItemVariant API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the variant | Long |
| **itemId** | The ID of the dynamic content item | Long |

#### Method getDynamicContentItemVariants

Signatures:

-   Iterable<org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant> getDynamicContentItemVariants(org.zendesk.client.v2.model.dynamic.DynamicContentItem item);
    

The zendesk/getDynamicContentItemVariants API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **item** | The dynamic content item; only its ID is used | DynamicContentItem |

#### Method getDynamicContentItems

Signatures:

-   Iterable<org.zendesk.client.v2.model.dynamic.DynamicContentItem> getDynamicContentItems();
    

The zendesk/getDynamicContentItems API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getForum

Signatures:

-   org.zendesk.client.v2.model.Forum getForum(long id);
    

The zendesk/getForum API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the forum | Long |

#### Method getForums

Signatures:

-   Iterable<org.zendesk.client.v2.model.Forum> getForums();
    
-   java.util.List<org.zendesk.client.v2.model.Forum> getForums(long category\_id);
    

The zendesk/getForums API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category\_id** | The ID of the category of the forums | Long |

#### Method getGroup

Signatures:

-   org.zendesk.client.v2.model.Group getGroup(long id);
    

The zendesk/getGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the group | Long |

#### Method getGroupMembership

Signatures:

-   org.zendesk.client.v2.model.GroupMembership getGroupMembership(long id);
    
-   org.zendesk.client.v2.model.GroupMembership getGroupMembership(long user\_id, long group\_membership\_id);
    

The zendesk/getGroupMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group\_membership\_id** | The ID of the group membership | Long |
| **id** | The ID of the group membership | Long |
| **user\_id** | The ID of the user | Long |

#### Method getGroupMembershipByUser

Signatures:

-   Iterable<org.zendesk.client.v2.model.GroupMembership> getGroupMembershipByUser(long user\_id);
    

The zendesk/getGroupMembershipByUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user\_id** | The ID of the user | Long |

#### Method getGroupMemberships

Signatures:

-   Iterable<org.zendesk.client.v2.model.GroupMembership> getGroupMemberships();
    
-   Iterable<org.zendesk.client.v2.model.GroupMembership> getGroupMemberships(long group\_id);
    

The zendesk/getGroupMemberships API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group\_id** | The ID of the group | Long |

#### Method getGroupOrganization

Signatures:

-   org.zendesk.client.v2.model.OrganizationMembership getGroupOrganization(long user\_id, long organization\_membership\_id);
    

The zendesk/getGroupOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization\_membership\_id** | The ID of the organization membership | Long |
| **user\_id** | The ID of the user | Long |

#### Method getGroupUsers

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> getGroupUsers(long id);
    

The zendesk/getGroupUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the group | Long |

#### Method getGroups

Signatures:

-   Iterable<org.zendesk.client.v2.model.Group> getGroups();
    

The zendesk/getGroups API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getHelpCenterLocales

Signatures:

-   java.util.List<String> getHelpCenterLocales();
    

The zendesk/getHelpCenterLocales API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getHolidaysForSchedule

Signatures:

-   Iterable<org.zendesk.client.v2.model.schedules.Holiday> getHolidaysForSchedule(Long scheduleId);
    
-   Iterable<org.zendesk.client.v2.model.schedules.Holiday> getHolidaysForSchedule(org.zendesk.client.v2.model.schedules.Schedule schedule);
    

The zendesk/getHolidaysForSchedule API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **schedule** | The business hours schedule; only its ID is used | Schedule |
| **scheduleId** | The ID of the business hours schedule | Long |

#### Method getIncrementalTicketsResult

Signatures:

-   java.util.Map getIncrementalTicketsResult(long unixEpochTime);
    

The zendesk/getIncrementalTicketsResult API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **unixEpochTime** | The time to start the export from, in seconds since the Unix epoch | Long |

#### Method getJiraLinks

Signatures:

-   Iterable<org.zendesk.client.v2.model.JiraLink> getJiraLinks();
    

The zendesk/getJiraLinks API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getJobStatus

Signatures:

-   org.zendesk.client.v2.model.JobStatus getJobStatus(org.zendesk.client.v2.model.JobStatus status);
    

The zendesk/getJobStatus API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **status** | The job status, as returned by a bulk or async method; only its ID is used | JobStatus |

#### Method getJobStatusAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> getJobStatusAsync(org.zendesk.client.v2.model.JobStatus status);
    

The zendesk/getJobStatusAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **status** | The job status, as returned by a bulk or async method; only its ID is used | JobStatus |

#### Method getJobStatuses

Signatures:

-   java.util.List<org.zendesk.client.v2.model.JobStatus> getJobStatuses(java.util.List<org.zendesk.client.v2.model.JobStatus> statuses);
    

The zendesk/getJobStatuses API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **statuses** | The job statuses, as returned by bulk or async methods; only their IDs are used | List |

#### Method getJobStatusesAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<java.util.List<org.zendesk.client.v2.model.JobStatus>> getJobStatusesAsync(java.util.List<org.zendesk.client.v2.model.JobStatus> statuses);
    

The zendesk/getJobStatusesAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **statuses** | The job statuses, as returned by bulk or async methods; only their IDs are used | List |

#### Method getLocales

Signatures:

-   Iterable<org.zendesk.client.v2.model.Locale> getLocales();
    

The zendesk/getLocales API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getMacro

Signatures:

-   org.zendesk.client.v2.model.Macro getMacro(long macroId);
    

The zendesk/getMacro API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **macroId** | The ID of the macro | Long |

#### Method getMacros

Signatures:

-   Iterable<org.zendesk.client.v2.model.Macro> getMacros();
    

The zendesk/getMacros API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getOpenRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getOpenRequests();
    

The zendesk/getOpenRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getOrganization

Signatures:

-   org.zendesk.client.v2.model.Organization getOrganization(long id);
    

The zendesk/getOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |

#### Method getOrganizationFields

Signatures:

-   Iterable<org.zendesk.client.v2.model.OrganizationField> getOrganizationFields();
    

The zendesk/getOrganizationFields API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getOrganizationMembership

Signatures:

-   org.zendesk.client.v2.model.OrganizationMembership getOrganizationMembership(long id);
    

The zendesk/getOrganizationMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization membership | Long |

#### Method getOrganizationMembershipByUser

Signatures:

-   Iterable<org.zendesk.client.v2.model.OrganizationMembership> getOrganizationMembershipByUser(long user\_id);
    

The zendesk/getOrganizationMembershipByUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user\_id** | The ID of the user | Long |

#### Method getOrganizationMembershipForUser

Signatures:

-   org.zendesk.client.v2.model.OrganizationMembership getOrganizationMembershipForUser(long user\_id, long id);
    

The zendesk/getOrganizationMembershipForUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization membership | Long |
| **user\_id** | The ID of the user | Long |

#### Method getOrganizationMemberships

Signatures:

-   Iterable<org.zendesk.client.v2.model.OrganizationMembership> getOrganizationMemberships();
    

The zendesk/getOrganizationMemberships API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getOrganizationMembershipsForOrg

Signatures:

-   Iterable<org.zendesk.client.v2.model.OrganizationMembership> getOrganizationMembershipsForOrg(long organization\_id);
    

The zendesk/getOrganizationMembershipsForOrg API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization\_id** | The ID of the organization | Long |

#### Method getOrganizationMembershipsForUser

Signatures:

-   Iterable<org.zendesk.client.v2.model.OrganizationMembership> getOrganizationMembershipsForUser(long user\_id);
    

The zendesk/getOrganizationMembershipsForUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user\_id** | The ID of the user | Long |

#### Method getOrganizationRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getOrganizationRequests(long organizationId);
    

The zendesk/getOrganizationRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationId** | The ID of the organization | Long |

#### Method getOrganizationTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getOrganizationTickets(long organizationId);
    

The zendesk/getOrganizationTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationId** | The ID of the organization | Long |

#### Method getOrganizationUsers

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> getOrganizationUsers(long id);
    

The zendesk/getOrganizationUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |

#### Method getOrganizations

Signatures:

-   Iterable<org.zendesk.client.v2.model.Organization> getOrganizations();
    
-   java.util.List<org.zendesk.client.v2.model.Organization> getOrganizations(long id, long\[\] ids);
    

The zendesk/getOrganizations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first organization to get | Long |
| **ids** | The IDs of more organizations to get | long\[\] |

#### Method getOrganizationsIncrementally

Signatures:

-   Iterable<org.zendesk.client.v2.model.Organization> getOrganizationsIncrementally(java.util.Date startTime);
    

The zendesk/getOrganizationsIncrementally API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **startTime** | The time to start the export from: only the items changed since then are returned | Date |

#### Method getPermissionGroup

Signatures:

-   org.zendesk.client.v2.model.hc.PermissionGroup getPermissionGroup(long id);
    

The zendesk/getPermissionGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the permission group | Long |

#### Method getPermissionGroups

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.PermissionGroup> getPermissionGroups();
    

The zendesk/getPermissionGroups API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getRecentTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getRecentTickets();
    

The zendesk/getRecentTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getRequest

Signatures:

-   org.zendesk.client.v2.model.Request getRequest(long id);
    

The zendesk/getRequest API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the request | Long |

#### Method getRequestComment

Signatures:

-   org.zendesk.client.v2.model.Comment getRequestComment(long requestId, long commentId);
    
-   org.zendesk.client.v2.model.Comment getRequestComment(org.zendesk.client.v2.model.Request request, long commentId);
    
-   org.zendesk.client.v2.model.Comment getRequestComment(org.zendesk.client.v2.model.Request request, org.zendesk.client.v2.model.Comment comment);
    

The zendesk/getRequestComment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **comment** | The comment; only its ID is used | Comment |
| **commentId** | The ID of the comment | Long |
| **request** | The request; only its ID is used | Request |
| **requestId** | The ID of the request | Long |

#### Method getRequestComments

Signatures:

-   Iterable<org.zendesk.client.v2.model.Comment> getRequestComments(long id);
    
-   Iterable<org.zendesk.client.v2.model.Comment> getRequestComments(org.zendesk.client.v2.model.Request request);
    

The zendesk/getRequestComments API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the request | Long |
| **request** | The request; only its ID is used | Request |

#### Method getRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getRequests();
    

The zendesk/getRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getSatisfactionRating

Signatures:

-   org.zendesk.client.v2.model.SatisfactionRating getSatisfactionRating(long id);
    

The zendesk/getSatisfactionRating API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the satisfaction rating | Long |

#### Method getSatisfactionRatings

Signatures:

-   Iterable<org.zendesk.client.v2.model.SatisfactionRating> getSatisfactionRatings();
    

The zendesk/getSatisfactionRatings API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getSchedule

Signatures:

-   org.zendesk.client.v2.model.schedules.Schedule getSchedule(Long scheduleId);
    
-   org.zendesk.client.v2.model.schedules.Schedule getSchedule(org.zendesk.client.v2.model.schedules.Schedule schedule);
    

The zendesk/getSchedule API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **schedule** | The business hours schedule; only its ID is used | Schedule |
| **scheduleId** | The ID of the business hours schedule | Long |

#### Method getSchedules

Signatures:

-   Iterable<org.zendesk.client.v2.model.schedules.Schedule> getSchedules();
    

The zendesk/getSchedules API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getSearchTicketResults

Signatures:

-   java.util.Optional<org.zendesk.client.v2.model.TicketPage> getSearchTicketResults(String query, java.util.Map<String, Object> queryParams, String sortBy, org.zendesk.client.v2.model.SortOrder sortOrder);
    

The zendesk/getSearchTicketResults API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **query** | The search query; type:ticket is added to it | String |
| **queryParams** | More query parameters of the search, such as page and per\_page | Map |
| **sortBy** | The field to sort by, such as created\_at, updated\_at, priority, status or ticket\_type; used only when sortOrder is set too | String |
| **sortOrder** | The sort order, ASCENDING or DESCENDING; used only when sortBy is set too | SortOrder |

#### Method getSection

Signatures:

-   org.zendesk.client.v2.model.hc.Section getSection(long id);
    

The zendesk/getSection API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the section | Long |

#### Method getSectionSubscriptions

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getSectionSubscriptions(Long sectionId);
    
-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getSectionSubscriptions(Long sectionId, String locale);
    

The zendesk/getSectionSubscriptions API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **locale** | The locale of the section, such as en-us | String |
| **sectionId** | The ID of the section | Long |

#### Method getSectionTranslations

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Translation> getSectionTranslations(Long sectionId);
    

The zendesk/getSectionTranslations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **sectionId** | The ID of the section | Long |

#### Method getSections

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Section> getSections();
    
-   Iterable<org.zendesk.client.v2.model.hc.Section> getSections(org.zendesk.client.v2.model.hc.Category category);
    
-   Iterable<org.zendesk.client.v2.model.hc.Section> getSections(org.zendesk.client.v2.model.hc.UserSegment userSegment);
    

The zendesk/getSections API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category** | The category whose sections to get; only its ID is used | Category |
| **userSegment** | The user segment whose sections to get; only its ID is used | UserSegment |

#### Method getSolvedRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getSolvedRequests();
    

The zendesk/getSolvedRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getSuspendedTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.SuspendedTicket> getSuspendedTickets();
    

The zendesk/getSuspendedTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTarget

Signatures:

-   org.zendesk.client.v2.model.targets.Target getTarget(long id);
    

The zendesk/getTarget API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the target | Long |

#### Method getTargets

Signatures:

-   Iterable<org.zendesk.client.v2.model.targets.Target> getTargets();
    

The zendesk/getTargets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTicket

Signatures:

-   org.zendesk.client.v2.model.Ticket getTicket(long id);
    

The zendesk/getTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |

#### Method getTicketAudit

Signatures:

-   org.zendesk.client.v2.model.Audit getTicketAudit(long ticketId, long auditId);
    
-   org.zendesk.client.v2.model.Audit getTicketAudit(org.zendesk.client.v2.model.Ticket ticket, long id);
    
-   org.zendesk.client.v2.model.Audit getTicketAudit(org.zendesk.client.v2.model.Ticket ticket, org.zendesk.client.v2.model.Audit audit);
    

The zendesk/getTicketAudit API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **audit** | The audit of the ticket; only its ID is used | Audit |
| **auditId** | The ID of the audit of the ticket | Long |
| **id** | The ID of the audit | Long |
| **ticket** | The ticket; only its ID is used | Ticket |
| **ticketId** | The ID of the ticket | Long |

#### Method getTicketAudits

Signatures:

-   Iterable<org.zendesk.client.v2.model.Audit> getTicketAudits(Long ticketId0);
    
-   Iterable<org.zendesk.client.v2.model.Audit> getTicketAudits(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/getTicketAudits API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticket** | The ticket; only its ID is used | Ticket |
| **ticketId0** | The ID of the ticket | Long |

#### Method getTicketCollaborators

Signatures:

-   java.util.List<org.zendesk.client.v2.model.User> getTicketCollaborators(long id);
    

The zendesk/getTicketCollaborators API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |

#### Method getTicketComments

Signatures:

-   Iterable<org.zendesk.client.v2.model.Comment> getTicketComments(long id);
    
-   Iterable<org.zendesk.client.v2.model.Comment> getTicketComments(long id, org.zendesk.client.v2.model.SortOrder order);
    

The zendesk/getTicketComments API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **order** | The sort order of the comments by creation time, ASCENDING or DESCENDING | SortOrder |

#### Method getTicketField

Signatures:

-   org.zendesk.client.v2.model.Field getTicketField(long id);
    

The zendesk/getTicketField API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket field | Long |

#### Method getTicketFields

Signatures:

-   Iterable<org.zendesk.client.v2.model.Field> getTicketFields();
    

The zendesk/getTicketFields API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTicketForm

Signatures:

-   org.zendesk.client.v2.model.TicketForm getTicketForm(long id);
    

The zendesk/getTicketForm API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket form | Long |

#### Method getTicketForms

Signatures:

-   java.util.List<org.zendesk.client.v2.model.TicketForm> getTicketForms();
    

The zendesk/getTicketForms API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTicketFromSearchWithExport

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketFromSearchWithExport(String searchTerm);
    
-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketFromSearchWithExport(String searchTerm, int pageSize);
    

The zendesk/getTicketFromSearchWithExport API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **pageSize** | The number of tickets per page, at most 1000; 100 when not set | Integer |
| **searchTerm** | The search query; only tickets are searched | String |

#### Method getTicketIncidents

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketIncidents(long id);
    

The zendesk/getTicketIncidents API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the problem ticket | Long |

#### Method getTicketMetric

Signatures:

-   org.zendesk.client.v2.model.Metric getTicketMetric(long id);
    

The zendesk/getTicketMetric API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket metric | Long |

#### Method getTicketMetricByTicket

Signatures:

-   org.zendesk.client.v2.model.Metric getTicketMetricByTicket(long id);
    

The zendesk/getTicketMetricByTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |

#### Method getTicketMetrics

Signatures:

-   Iterable<org.zendesk.client.v2.model.Metric> getTicketMetrics();
    

The zendesk/getTicketMetrics API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTickets();
    
-   java.util.List<org.zendesk.client.v2.model.Ticket> getTickets(long id, long\[\] ids);
    

The zendesk/getTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first ticket to get | Long |
| **ids** | The IDs of more tickets to get, up to 100 in all | long\[\] |

#### Method getTicketsByExternalId

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketsByExternalId(String externalId);
    
-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketsByExternalId(String externalId, boolean includeArchived);
    

The zendesk/getTicketsByExternalId API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **externalId** | The external ID of the tickets | String |
| **includeArchived** | Whether to search the archived tickets too when no ticket has the external ID; false when not set | Boolean |

#### Method getTicketsCount

Signatures:

-   org.zendesk.client.v2.model.TicketCount getTicketsCount();
    

The zendesk/getTicketsCount API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTicketsCountForOrganization

Signatures:

-   org.zendesk.client.v2.model.TicketCount getTicketsCountForOrganization(long id);
    

The zendesk/getTicketsCountForOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |

#### Method getTicketsFromSearch

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketsFromSearch(String searchTerm);
    

The zendesk/getTicketsFromSearch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **searchTerm** | The search query; only tickets are searched | String |

#### Method getTicketsIncrementally

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketsIncrementally(java.util.Date startTime);
    
-   Iterable<org.zendesk.client.v2.model.Ticket> getTicketsIncrementally(java.util.Date startTime, java.util.Date endTime);
    

The zendesk/getTicketsIncrementally API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **endTime** | Deprecated: Zendesk has no end time for the incremental export and ignores it | Date |
| **startTime** | The time to start the export from: only the items changed since then are returned | Date |

#### Method getTimeZones

Signatures:

-   java.util.List<org.zendesk.client.v2.model.TimeZone> getTimeZones();
    

The zendesk/getTimeZones API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getTopic

Signatures:

-   org.zendesk.client.v2.model.Topic getTopic(long id);
    

The zendesk/getTopic API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the topic | Long |

#### Method getTopics

Signatures:

-   Iterable<org.zendesk.client.v2.model.Topic> getTopics();
    
-   Iterable<org.zendesk.client.v2.model.Topic> getTopics(org.zendesk.client.v2.model.hc.UserSegment userSegment);
    
-   java.util.List<org.zendesk.client.v2.model.Topic> getTopics(long forum\_id);
    
-   java.util.List<org.zendesk.client.v2.model.Topic> getTopics(long id, long\[\] ids);
    

The zendesk/getTopics API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **forum\_id** | The ID of the forum whose topics to get | Long |
| **id** | The ID of the first topic to get | Long |
| **ids** | The IDs of more topics to get | long\[\] |
| **userSegment** | The user segment whose topics to get; only its ID is used | UserSegment |

#### Method getTopicsByUser

Signatures:

-   java.util.List<org.zendesk.client.v2.model.Topic> getTopicsByUser(long user\_id);
    

The zendesk/getTopicsByUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user\_id** | The ID of the user | Long |

#### Method getTrigger

Signatures:

-   org.zendesk.client.v2.model.Trigger getTrigger(long id);
    

The zendesk/getTrigger API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the trigger | Long |

#### Method getTriggers

Signatures:

-   Iterable<org.zendesk.client.v2.model.Trigger> getTriggers();
    
-   Iterable<org.zendesk.client.v2.model.Trigger> getTriggers(String categoryId0, boolean active, String sortBy, org.zendesk.client.v2.model.SortOrder sortOrder);
    

The zendesk/getTriggers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **active** | Whether to return only the active triggers (true) or only the inactive triggers (false) | Boolean |
| **categoryId0** | The ID of the trigger category to filter by | String |
| **sortBy** | The field to sort by: alphabetical, created\_at, updated\_at, usage\_1h, usage\_24h or usage\_7d; by position when not set | String |
| **sortOrder** | The sort order, ASCENDING or DESCENDING | SortOrder |

#### Method getTwitterMonitors

Signatures:

-   Iterable<org.zendesk.client.v2.model.TwitterMonitor> getTwitterMonitors();
    

The zendesk/getTwitterMonitors API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getUser

Signatures:

-   org.zendesk.client.v2.model.User getUser(long id);
    

The zendesk/getUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method getUserCCDTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getUserCCDTickets(long userId);
    

The zendesk/getUserCCDTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The ID of the user | Long |

#### Method getUserFields

Signatures:

-   Iterable<org.zendesk.client.v2.model.UserField> getUserFields();
    

The zendesk/getUserFields API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getUserIdentities

Signatures:

-   java.util.List<org.zendesk.client.v2.model.Identity> getUserIdentities(long userId);
    
-   java.util.List<org.zendesk.client.v2.model.Identity> getUserIdentities(org.zendesk.client.v2.model.User user);
    

The zendesk/getUserIdentities API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method getUserIdentity

Signatures:

-   org.zendesk.client.v2.model.Identity getUserIdentity(long userId, long identityId);
    
-   org.zendesk.client.v2.model.Identity getUserIdentity(org.zendesk.client.v2.model.User user, long identityId);
    
-   org.zendesk.client.v2.model.Identity getUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/getUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity of the user; only its ID is used | Identity |
| **identityId** | The ID of the identity of the user | Long |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method getUserRelatedInfo

Signatures:

-   org.zendesk.client.v2.model.UserRelatedInfo getUserRelatedInfo(long userId);
    

The zendesk/getUserRelatedInfo API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The ID of the user | Long |

#### Method getUserRequestedTickets

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getUserRequestedTickets(long userId);
    

The zendesk/getUserRequestedTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userId** | The ID of the user | Long |

#### Method getUserRequests

Signatures:

-   Iterable<org.zendesk.client.v2.model.Request> getUserRequests(long id);
    
-   Iterable<org.zendesk.client.v2.model.Request> getUserRequests(org.zendesk.client.v2.model.User user);
    

The zendesk/getUserRequests API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |
| **user** | The user; only its ID is used | User |

#### Method getUserSegment

Signatures:

-   org.zendesk.client.v2.model.hc.UserSegment getUserSegment(long id);
    

The zendesk/getUserSegment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user segment | Long |

#### Method getUserSegments

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.UserSegment> getUserSegments();
    
-   Iterable<org.zendesk.client.v2.model.hc.UserSegment> getUserSegments(long id);
    

The zendesk/getUserSegments API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method getUserSegmentsApplicable

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.UserSegment> getUserSegmentsApplicable();
    

The zendesk/getUserSegmentsApplicable API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method getUserSubscriptions

Signatures:

-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getUserSubscriptions(Long userId0);
    
-   Iterable<org.zendesk.client.v2.model.hc.Subscription> getUserSubscriptions(org.zendesk.client.v2.model.User user);
    

The zendesk/getUserSubscriptions API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user** | The user; only its ID is used | User |
| **userId0** | The ID of the user | Long |

#### Method getUsers

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> getUsers();
    
-   java.util.List<org.zendesk.client.v2.model.User> getUsers(long id, long\[\] ids);
    

The zendesk/getUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first user to get | Long |
| **ids** | The IDs of more users to get, up to 100 in all | long\[\] |

#### Method getUsersByExternalIds

Signatures:

-   java.util.List<org.zendesk.client.v2.model.User> getUsersByExternalIds(String externalId, String\[\] externalIds);
    
-   java.util.List<org.zendesk.client.v2.model.User> getUsersByExternalIds(long externalId0, long\[\] externalId0s);
    

The zendesk/getUsersByExternalIds API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **externalId** | The external ID of the first user to get | String |
| **externalId0** | The external ID of the first user to get | Long |
| **externalId0s** | The external IDs of more users to get | long\[\] |
| **externalIds** | The external IDs of more users to get | String\[\] |

#### Method getUsersByRole

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> getUsersByRole(String role, String\[\] roles);
    

The zendesk/getUsersByRole API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **role** | The role of the users to get: end-user, agent or admin | String |
| **roles** | More roles of the users to get | String\[\] |

#### Method getUsersIncrementally

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> getUsersIncrementally(java.util.Date startTime);
    

The zendesk/getUsersIncrementally API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **startTime** | The time to start the export from: only the items changed since then are returned | Date |

#### Method getView

Signatures:

-   Iterable<org.zendesk.client.v2.model.Ticket> getView(long id);
    

The zendesk/getView API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the view | Long |

#### Method getViews

Signatures:

-   Iterable<org.zendesk.client.v2.model.View> getViews();
    

The zendesk/getViews API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method importTicket

Signatures:

-   org.zendesk.client.v2.model.Ticket importTicket(org.zendesk.client.v2.model.TicketImport ticketImport);
    

The zendesk/importTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketImport** | The ticket to import | TicketImport |

#### Method importTopic

Signatures:

-   org.zendesk.client.v2.model.Topic importTopic(org.zendesk.client.v2.model.Topic topic);
    

The zendesk/importTopic API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **topic** | The topic to import | Topic |

#### Method listHelpCenterLocales

Signatures:

-   org.zendesk.client.v2.model.hc.Locales listHelpCenterLocales();
    

The zendesk/listHelpCenterLocales API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method lookupOrganizationsByExternalId

Signatures:

-   Iterable<org.zendesk.client.v2.model.Organization> lookupOrganizationsByExternalId(String externalId);
    

The zendesk/lookupOrganizationsByExternalId API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **externalId** | The external ID of the organizations | String |

#### Method lookupUserByEmail

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> lookupUserByEmail(String email);
    

The zendesk/lookupUserByEmail API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **email** | The email address to search for | String |

#### Method lookupUserByExternalId

Signatures:

-   Iterable<org.zendesk.client.v2.model.User> lookupUserByExternalId(String externalId);
    

The zendesk/lookupUserByExternalId API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **externalId** | The external ID of the users | String |

#### Method macrosShowChangesToTicket

Signatures:

-   org.zendesk.client.v2.model.Ticket macrosShowChangesToTicket(long macroId);
    

The zendesk/macrosShowChangesToTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **macroId** | The ID of the macro | Long |

#### Method macrosShowTicketAfterChanges

Signatures:

-   org.zendesk.client.v2.model.Ticket macrosShowTicketAfterChanges(long ticketId, long macroId);
    

The zendesk/macrosShowTicketAfterChanges API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **macroId** | The ID of the macro | Long |
| **ticketId** | The ID of the ticket | Long |

#### Method makePrivateTicketAudit

Signatures:

-   void makePrivateTicketAudit(long ticketId, long auditId);
    
-   void makePrivateTicketAudit(org.zendesk.client.v2.model.Ticket ticket, long id);
    
-   void makePrivateTicketAudit(org.zendesk.client.v2.model.Ticket ticket, org.zendesk.client.v2.model.Audit audit);
    

The zendesk/makePrivateTicketAudit API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **audit** | The audit of the ticket; only its ID is used | Audit |
| **auditId** | The ID of the audit of the ticket | Long |
| **id** | The ID of the audit | Long |
| **ticket** | The ticket; only its ID is used | Ticket |
| **ticketId** | The ID of the ticket | Long |

#### Method markTicketAsSpam

Signatures:

-   void markTicketAsSpam(long id);
    
-   void markTicketAsSpam(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/markTicketAsSpam API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **ticket** | The ticket; only its ID is used | Ticket |

#### Method mergeUsers

Signatures:

-   org.zendesk.client.v2.model.User mergeUsers(long userIdThatWillRemain, long userIdThatWillBeMerged);
    

The zendesk/mergeUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userIdThatWillBeMerged** | The ID of the end user to merge into the other one | Long |
| **userIdThatWillRemain** | The ID of the end user that remains | Long |

#### Method notifyApp

Signatures:

-   void notifyApp(String json);
    

The zendesk/notifyApp API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **json** | The JSON body of the notification, with the app ID, the event and the body | String |

#### Method permanentlyDeleteTicket

Signatures:

-   org.zendesk.client.v2.model.JobStatus permanentlyDeleteTicket(long id);
    
-   org.zendesk.client.v2.model.JobStatus permanentlyDeleteTicket(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/permanentlyDeleteTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the deleted ticket | Long |
| **ticket** | The ticket; only its ID is used | Ticket |

#### Method permanentlyDeleteTickets

Signatures:

-   org.zendesk.client.v2.model.JobStatus permanentlyDeleteTickets(long id, long\[\] ids);
    

The zendesk/permanentlyDeleteTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the first deleted ticket | Long |
| **ids** | The IDs of more deleted tickets | long\[\] |

#### Method permanentlyDeleteUser

Signatures:

-   org.zendesk.client.v2.model.User permanentlyDeleteUser(long id);
    
-   org.zendesk.client.v2.model.User permanentlyDeleteUser(org.zendesk.client.v2.model.User user);
    

The zendesk/permanentlyDeleteUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the deleted user | Long |
| **user** | The user; only its ID is used | User |

#### Method queueCreateTicketAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> queueCreateTicketAsync(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/queueCreateTicketAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticket** | The ticket to create | Ticket |

#### Method removeTagFromOrganisations

Signatures:

-   java.util.List<String> removeTagFromOrganisations(long id, String\[\] tags);
    

The zendesk/removeTagFromOrganisations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |
| **tags** | The tags to remove | String\[\] |

#### Method removeTagFromTicket

Signatures:

-   java.util.List<String> removeTagFromTicket(long id, String\[\] tags);
    

The zendesk/removeTagFromTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **tags** | The tags to remove | String\[\] |

#### Method removeTagFromTopics

Signatures:

-   java.util.List<String> removeTagFromTopics(long id, String\[\] tags);
    

The zendesk/removeTagFromTopics API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the topic | Long |
| **tags** | The tags to remove | String\[\] |

#### Method requestVerifyUserIdentity

Signatures:

-   org.zendesk.client.v2.model.Identity requestVerifyUserIdentity(long userId, long identityId);
    
-   org.zendesk.client.v2.model.Identity requestVerifyUserIdentity(org.zendesk.client.v2.model.User user, long identityId);
    
-   org.zendesk.client.v2.model.Identity requestVerifyUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/requestVerifyUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity of the user; only its ID is used | Identity |
| **identityId** | The ID of the identity of the user | Long |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method resetUserPassword

Signatures:

-   void resetUserPassword(long id, String password);
    
-   void resetUserPassword(org.zendesk.client.v2.model.User user, String password);
    

The zendesk/resetUserPassword API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |
| **password** | The new password | String |
| **user** | The user; only its ID is used | User |

#### Method searchTriggers

Signatures:

-   Iterable<org.zendesk.client.v2.model.Trigger> searchTriggers(String query);
    
-   Iterable<org.zendesk.client.v2.model.Trigger> searchTriggers(String query, boolean active, String sortBy, org.zendesk.client.v2.model.SortOrder sortOrder);
    

The zendesk/searchTriggers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **active** | Whether to return only the active triggers (true) or only the inactive triggers (false) | Boolean |
| **query** | The text to search for in the titles of the triggers | String |
| **sortBy** | The field to sort by: alphabetical, created\_at, updated\_at, usage\_1h, usage\_24h or usage\_7d; by position when not set | String |
| **sortOrder** | The sort order, ASCENDING or DESCENDING | SortOrder |

#### Method setGroupMembershipAsDefault

Signatures:

-   java.util.List<org.zendesk.client.v2.model.GroupMembership> setGroupMembershipAsDefault(long user\_id, org.zendesk.client.v2.model.GroupMembership groupMembership);
    

The zendesk/setGroupMembershipAsDefault API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **groupMembership** | The group membership to make the default; only its ID is used | GroupMembership |
| **user\_id** | The ID of the user | Long |

#### Method setOrganizationMembershipAsDefault

Signatures:

-   java.util.List<org.zendesk.client.v2.model.OrganizationMembership> setOrganizationMembershipAsDefault(long user\_id, org.zendesk.client.v2.model.OrganizationMembership organizationMembership);
    

The zendesk/setOrganizationMembershipAsDefault API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationMembership** | The organization membership to make the default; only its ID is used | OrganizationMembership |
| **user\_id** | The ID of the user | Long |

#### Method setTagOnOrganisations

Signatures:

-   java.util.List<String> setTagOnOrganisations(long id, String\[\] tags);
    

The zendesk/setTagOnOrganisations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the organization | Long |
| **tags** | The tags of the organization | String\[\] |

#### Method setTagOnTicket

Signatures:

-   java.util.List<String> setTagOnTicket(long id, String\[\] tags);
    

The zendesk/setTagOnTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the ticket | Long |
| **tags** | The tags of the ticket | String\[\] |

#### Method setTagOnTopics

Signatures:

-   java.util.List<String> setTagOnTopics(long id, String\[\] tags);
    

The zendesk/setTagOnTopics API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the topic | Long |
| **tags** | The tags of the topic | String\[\] |

#### Method setUserPrimaryIdentity

Signatures:

-   java.util.List<org.zendesk.client.v2.model.Identity> setUserPrimaryIdentity(long userId, long identityId);
    
-   java.util.List<org.zendesk.client.v2.model.Identity> setUserPrimaryIdentity(org.zendesk.client.v2.model.User user, long identityId);
    
-   java.util.List<org.zendesk.client.v2.model.Identity> setUserPrimaryIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/setUserPrimaryIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity of the user; only its ID is used | Identity |
| **identityId** | The ID of the identity of the user | Long |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method showArticleTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation showArticleTranslation(long articleId0, String locale);
    

The zendesk/showArticleTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId0** | The ID of the article | Long |
| **locale** | The locale of the translation, such as en-us | String |

#### Method showCategoryTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation showCategoryTranslation(long categoryId1, String locale);
    

The zendesk/showCategoryTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **categoryId1** | The ID of the category | Long |
| **locale** | The locale of the translation, such as en-us | String |

#### Method showSectionTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation showSectionTranslation(long sectionId0, String locale);
    

The zendesk/showSectionTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **locale** | The locale of the translation, such as en-us | String |
| **sectionId0** | The ID of the section | Long |

#### Method suspendUser

Signatures:

-   org.zendesk.client.v2.model.User suspendUser(long id);
    

The zendesk/suspendUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method trustTicketAudit

Signatures:

-   void trustTicketAudit(long ticketId, long auditId);
    
-   void trustTicketAudit(org.zendesk.client.v2.model.Ticket ticket, long id);
    
-   void trustTicketAudit(org.zendesk.client.v2.model.Ticket ticket, org.zendesk.client.v2.model.Audit audit);
    

The zendesk/trustTicketAudit API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **audit** | The audit of the ticket; only its ID is used | Audit |
| **auditId** | The ID of the audit of the ticket | Long |
| **id** | The ID of the audit | Long |
| **ticket** | The ticket; only its ID is used | Ticket |
| **ticketId** | The ID of the ticket | Long |

#### Method unassignOrganizationMembership

Signatures:

-   void unassignOrganizationMembership(long user\_id, long organization\_id);
    

The zendesk/unassignOrganizationMembership API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization\_id** | The ID of the organization | Long |
| **user\_id** | The ID of the user | Long |

#### Method unsuspendUser

Signatures:

-   org.zendesk.client.v2.model.User unsuspendUser(long id);
    

The zendesk/unsuspendUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the user | Long |

#### Method updateArticle

Signatures:

-   org.zendesk.client.v2.model.hc.Article updateArticle(org.zendesk.client.v2.model.hc.Article article);
    

The zendesk/updateArticle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **article** | The article to update, with its ID | Article |

#### Method updateArticleTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation updateArticleTranslation(Long articleId, String locale, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/updateArticleTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **articleId** | The ID of the article | Long |
| **locale** | The locale of the translation, such as en-us | String |
| **translation** | The translation with the new values | Translation |

#### Method updateAutomation

Signatures:

-   org.zendesk.client.v2.model.Automation updateAutomation(Long automationId, org.zendesk.client.v2.model.Automation automation);
    

The zendesk/updateAutomation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **automation** | The automation with the new values | Automation |
| **automationId** | The ID of the automation | Long |

#### Method updateCategory

Signatures:

-   org.zendesk.client.v2.model.hc.Category updateCategory(org.zendesk.client.v2.model.hc.Category category);
    

The zendesk/updateCategory API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **category** | The category to update, with its ID | Category |

#### Method updateCategoryTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation updateCategoryTranslation(Long categoryId, String locale, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/updateCategoryTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **categoryId** | The ID of the category | Long |
| **locale** | The locale of the translation, such as en-us | String |
| **translation** | The translation with the new values | Translation |

#### Method updateContentTag

Signatures:

-   org.zendesk.client.v2.model.hc.ContentTag updateContentTag(org.zendesk.client.v2.model.hc.ContentTag contentTag);
    

The zendesk/updateContentTag API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentTag** | The content tag to update, with its ID | ContentTag |

#### Method updateDynamicContentItem

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItem updateDynamicContentItem(org.zendesk.client.v2.model.dynamic.DynamicContentItem item);
    

The zendesk/updateDynamicContentItem API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **item** | The dynamic content item to update, with its ID | DynamicContentItem |

#### Method updateDynamicContentItemVariant

Signatures:

-   org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant updateDynamicContentItemVariant(Long itemId, org.zendesk.client.v2.model.dynamic.DynamicContentItemVariant variant);
    

The zendesk/updateDynamicContentItemVariant API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **itemId** | The ID of the dynamic content item | Long |
| **variant** | The variant to update, with its ID | DynamicContentItemVariant |

#### Method updateForum

Signatures:

-   org.zendesk.client.v2.model.Forum updateForum(org.zendesk.client.v2.model.Forum forum);
    

The zendesk/updateForum API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **forum** | The forum to update, with its ID | Forum |

#### Method updateGroup

Signatures:

-   org.zendesk.client.v2.model.Group updateGroup(org.zendesk.client.v2.model.Group group);
    

The zendesk/updateGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **group** | The group to update, with its ID | Group |

#### Method updateInstallation

Signatures:

-   void updateInstallation(int installationId, String json);
    

The zendesk/updateInstallation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **installationId** | The ID of the app installation | Integer |
| **json** | The JSON body with the new values of the installation | String |

#### Method updateMacro

Signatures:

-   org.zendesk.client.v2.model.Macro updateMacro(Long macroId0, org.zendesk.client.v2.model.Macro macro);
    

The zendesk/updateMacro API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **macro** | The macro with the new values | Macro |
| **macroId0** | The ID of the macro to update | Long |

#### Method updateOrganization

Signatures:

-   org.zendesk.client.v2.model.Organization updateOrganization(org.zendesk.client.v2.model.Organization organization);
    

The zendesk/updateOrganization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organization** | The organization to update, with its ID | Organization |

#### Method updateOrganizations

Signatures:

-   org.zendesk.client.v2.model.JobStatus updateOrganizations(java.util.List<org.zendesk.client.v2.model.Organization> organizationList);
    
-   org.zendesk.client.v2.model.JobStatus updateOrganizations(org.zendesk.client.v2.model.Organization\[\] organizations);
    

The zendesk/updateOrganizations API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationList** | The organizations to update, with their IDs | List |
| **organizations** | The organizations to update, with their IDs | Organization\[\] |

#### Method updateOrganizationsAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> updateOrganizationsAsync(java.util.List<org.zendesk.client.v2.model.Organization> organizationList);
    

The zendesk/updateOrganizationsAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **organizationList** | The organizations to update, with their IDs | List |

#### Method updatePermissionGroup

Signatures:

-   org.zendesk.client.v2.model.hc.PermissionGroup updatePermissionGroup(org.zendesk.client.v2.model.hc.PermissionGroup permissionGroup);
    

The zendesk/updatePermissionGroup API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **permissionGroup** | The permission group to update, with its ID | PermissionGroup |

#### Method updateRequest

Signatures:

-   org.zendesk.client.v2.model.Request updateRequest(org.zendesk.client.v2.model.Request request);
    

The zendesk/updateRequest API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request to update, with its ID | Request |

#### Method updateSection

Signatures:

-   org.zendesk.client.v2.model.hc.Section updateSection(org.zendesk.client.v2.model.hc.Section section);
    

The zendesk/updateSection API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **section** | The section to update, with its ID | Section |

#### Method updateSectionTranslation

Signatures:

-   org.zendesk.client.v2.model.hc.Translation updateSectionTranslation(Long sectionId, String locale, org.zendesk.client.v2.model.hc.Translation translation);
    

The zendesk/updateSectionTranslation API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **locale** | The locale of the translation, such as en-us | String |
| **sectionId** | The ID of the section | Long |
| **translation** | The translation with the new values | Translation |

#### Method updateTicket

Signatures:

-   org.zendesk.client.v2.model.Ticket updateTicket(org.zendesk.client.v2.model.Ticket ticket);
    

The zendesk/updateTicket API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticket** | The ticket to update, with its ID | Ticket |

#### Method updateTicketField

Signatures:

-   org.zendesk.client.v2.model.Field updateTicketField(org.zendesk.client.v2.model.Field field);
    

The zendesk/updateTicketField API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **field** | The ticket field to update, with its ID | Field |

#### Method updateTicketForm

Signatures:

-   org.zendesk.client.v2.model.TicketForm updateTicketForm(org.zendesk.client.v2.model.TicketForm ticketForm);
    

The zendesk/updateTicketForm API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketForm** | The ticket form to update, with its ID | TicketForm |

#### Method updateTickets

Signatures:

-   org.zendesk.client.v2.model.JobStatus updateTickets(java.util.List<org.zendesk.client.v2.model.Ticket> ticketList);
    
-   org.zendesk.client.v2.model.JobStatus updateTickets(org.zendesk.client.v2.model.Ticket\[\] tickets);
    

The zendesk/updateTickets API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketList** | The tickets to update, with their IDs | List |
| **tickets** | The tickets to update, with their IDs | Ticket\[\] |

#### Method updateTicketsAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> updateTicketsAsync(java.util.List<org.zendesk.client.v2.model.Ticket> ticketList);
    

The zendesk/updateTicketsAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **ticketList** | The tickets to update, with their IDs | List |

#### Method updateTopic

Signatures:

-   org.zendesk.client.v2.model.Topic updateTopic(org.zendesk.client.v2.model.Topic topic);
    

The zendesk/updateTopic API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **topic** | The topic to update, with its ID | Topic |

#### Method updateTrigger

Signatures:

-   org.zendesk.client.v2.model.Trigger updateTrigger(Long triggerId0, org.zendesk.client.v2.model.Trigger trigger);
    

The zendesk/updateTrigger API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **trigger** | The trigger with the new values | Trigger |
| **triggerId0** | The ID of the trigger | Long |

#### Method updateUser

Signatures:

-   org.zendesk.client.v2.model.User updateUser(org.zendesk.client.v2.model.User user);
    

The zendesk/updateUser API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **user** | The user to update, with its ID | User |

#### Method updateUserIdentity

Signatures:

-   org.zendesk.client.v2.model.Identity updateUserIdentity(long userId, org.zendesk.client.v2.model.Identity identity);
    
-   org.zendesk.client.v2.model.Identity updateUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/updateUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity to update, with its ID | Identity |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method updateUserSegment

Signatures:

-   org.zendesk.client.v2.model.hc.UserSegment updateUserSegment(org.zendesk.client.v2.model.hc.UserSegment userSegment);
    

The zendesk/updateUserSegment API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **userSegment** | The user segment to update, with its ID | UserSegment |

#### Method updateUsers

Signatures:

-   org.zendesk.client.v2.model.JobStatus updateUsers(java.util.List<org.zendesk.client.v2.model.User> usersList);
    
-   org.zendesk.client.v2.model.JobStatus updateUsers(org.zendesk.client.v2.model.User\[\] users);
    

The zendesk/updateUsers API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **users** | The users to update, with their IDs | User\[\] |
| **usersList** | The users to update, with their IDs | List |

#### Method updateUsersAsync

Signatures:

-   org.asynchttpclient.ListenableFuture<org.zendesk.client.v2.model.JobStatus> updateUsersAsync(java.util.List<org.zendesk.client.v2.model.User> usersList);
    

The zendesk/updateUsersAsync API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **usersList** | The users to update, with their IDs | List |

#### Method verifyUserIdentity

Signatures:

-   org.zendesk.client.v2.model.Identity verifyUserIdentity(long userId, long identityId);
    
-   org.zendesk.client.v2.model.Identity verifyUserIdentity(org.zendesk.client.v2.model.User user, long identityId);
    
-   org.zendesk.client.v2.model.Identity verifyUserIdentity(org.zendesk.client.v2.model.User user, org.zendesk.client.v2.model.Identity identity);
    

The zendesk/verifyUserIdentity API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **identity** | The identity of the user; only its ID is used | Identity |
| **identityId** | The ID of the identity of the user | Long |
| **user** | The user; only its ID is used | User |
| **userId** | The ID of the user | Long |

#### Method warmUp

Signatures:

-   void warmUp();
    

The zendesk/warmUp API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

In addition to the parameters above, the zendesk API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelZendesk.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelZendesk.myParameterNameHere` header.

## Message Headers

The Zendesk component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelZendesk.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-zendesk/latest/org/apache/camel/component/zendesk/internal/ZendeskConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelZendesk.ticketId holds the ticketId parameter. The name without the dot, such as CamelZendeskTicketId, works too. |  | Object |

## Message Body

The message body at each side of the Zendesk component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `map` | One message per poll with the return value of the method: a Zendesk model object, such as the Ticket of getTicket. An Iterable or a List, such as the tickets of getTickets, is split into one message per element, and all its pages are read. getIncrementalTicketsResult gives a Map. |
| **Producer input** | `any` | The body is used only when inBody names a parameter of the method, and must then be of the type of that parameter: a Zendesk model object such as a Ticket for ticket of createTicket, a Long for id, or a byte\[\] for content of createUpload. JSON text or a Map is not turned into a model object: build it first. Without inBody the arguments come from the options and the CamelZendesk. headers.
Not known when `inBody` is set.

 |
| **Producer output** | `pojo`, `iterator`, `list`, `map` or `null` | The return value of the method: a Zendesk model object, such as the Ticket of getTicket and createTicket; an Iterable for the methods that list, such as getTickets, which reads the pages from Zendesk while it is iterated, with split for example; a List for some, such as the tags of addTagToTicket; a ListenableFuture for the Async methods; a Map for getIncrementalTicketsResult; null for the methods without a result, such as deleteTicket. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).