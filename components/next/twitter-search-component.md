# Twitter Search

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This twitter-search is deprecated and may be removed in a future release.

> **Note**
> This component is deprecated, and will be removed in a future release. It uses the twitter4j library, which has had no release since October 2022 and supports only version 1.1 of the X API. X lists v1.1 as legacy and recommends [version 2](https://docs.x.com/x-api/fundamentals/versioning). Since August 2023 many v1.1 endpoints are retired, so the search, timeline and direct message endpoints are not expected to work for most users. To use the X API, call version 2 with the [HTTP](http-component.md) component and an OAuth 2.0 token.

The Twitter Search component consumes search results.

-   **Category**: SaaS, Social
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 30 seconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, deprecated, since Camel 2.10
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/twitter.md), [Quarkus](../../camel-quarkus/next/reference/extensions/twitter.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`accessTokenSecret`](#_endpoint_query_option_accessTokenSecret), [`consumerKey`](#_endpoint_query_option_consumerKey), [`consumerSecret`](#_endpoint_query_option_consumerSecret), [`httpProxyPassword`](#_endpoint_query_option_httpProxyPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-twitter</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-twitter-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-twitter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-twitter` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (44) | [Component Options](#_generated_component) (13) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Usage

The credentials of the Twitter application are component options, for example in `application.properties`:

```properties
camel.component.twitter-search.consumer-key = {{env:TWITTER_CONSUMER_KEY}}
camel.component.twitter-search.consumer-secret = {{env:TWITTER_CONSUMER_SECRET}}
camel.component.twitter-search.access-token = {{env:TWITTER_ACCESS_TOKEN}}
camel.component.twitter-search.access-token-secret = {{env:TWITTER_ACCESS_TOKEN_SECRET}}
```

The following route polls the search every minute, and logs the text of each tweet:

```yaml
- route:
    from:
      uri: twitter-search:apachecamel
      parameters:
        delay: 60000
        lang: en
      steps:
        - log:
            message: "${body.text}"
```

A producer searches once for each message, and the body is the list of tweets. The `CamelTwitterKeywords` header overrides the keywords of the endpoint:

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setHeader:
            name: CamelTwitterKeywords
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: twitter-search:camel
        - log:
            message: "Found ${body.size()} tweets"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Twitter Search endpoint is configured using URI syntax:

```
twitter-search:keywords
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **keywords** (common) | **Required** The search query (the q of the Twitter search), which can use the search operators of Twitter such as OR and -. The CamelTwitterKeywords header overrides it for the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **type** (consumer) | 
How the consumer reads. With polling, each poll of the scheduler (see delay) reads the tweets or direct messages (sinceId and filterOld say which ones). With direct, the consumer also reads once when it starts, without a since id, and the scheduler then polls as well, starting after the newest id of that first read instead of sinceId (twitter-search and twitter-directmessage only when filterOld is on). The producer does not use it.

Enum values:

-   polling
    
-   direct
    





 | polling | EndpointType |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **distanceMetric** (consumer (advanced)) | 

The unit of radius in a geographic search: km for kilometers or mi for miles. Another value fails the creation of the endpoint.

Enum values:

-   km
    
-   mi
    





 | km | String |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **extendedMode** (consumer (advanced)) | Whether every Twitter API call of the endpoint asks for the extended mode of tweets (tweet\_mode=extended), so that getText() of a tweet returns its full text, also beyond 140 characters, instead of a truncated text. | true | boolean |
| **latitude** (consumer (advanced)) | The latitude, in decimal degrees, of the center of the area of a geographic search. A twitter-search consumer sends the geocode of the search only when latitude, longitude and radius are all set. The twitter-search producer and the other schemes do not use it. |  | Double |
| **locations** (consumer (advanced)) | Not used: no twitter-directmessage, twitter-search or twitter-timeline endpoint reads this option. |  | String |
| **longitude** (consumer (advanced)) | The longitude, in decimal degrees, of the center of the area of a geographic search. A twitter-search consumer sends the geocode of the search only when latitude, longitude and radius are all set. The twitter-search producer and the other schemes do not use it. |  | Double |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **radius** (consumer (advanced)) | The radius, in the unit of distanceMetric, of the area of a geographic search around latitude and longitude. A twitter-search consumer sends the geocode of the search only when latitude, longitude and radius are all set. The twitter-search producer and the other schemes do not use it. |  | Double |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **count** (filter) | The number of results to request per call (the count of the Twitter API): the tweets per page of a twitter-search search, the tweets per poll of a twitter-timeline polling consumer, and the direct messages per request of a twitter-directmessage consumer. It must be 1 or more. The CamelTwitterCount header overrides it for the twitter-search producer. | 5 | Integer |
| **filterOld** (filter) | Whether to skip what an earlier poll already returned, by keeping the highest id seen (in memory only, starting from sinceId). A twitter-search consumer sends that id as the since id of the search, so each poll returns newer tweets only; without it each poll repeats the whole search. A twitter-directmessage consumer drops the direct messages up to that id. It has no effect on a twitter-timeline consumer, which always polls with the since id of the newest tweet seen, nor on the twitter-search producer, which always sends the sinceId option. | true | boolean |
| **lang** (filter) | Restricts the search to tweets in this language, given as an ISO 639-1 code such as en (the lang of the Twitter search). Only twitter-search uses it; the CamelTwitterSearchLanguage header overrides it for the producer. |  | String |
| **numberOfPages** (filter) | For twitter-search, the number of pages of results to read per poll or per producer call: each further page is one more search request, and the reading stops early when there is no next page. A twitter-timeline polling consumer sends it as the page of the timeline request, so it selects which page to read, not how many. The CamelTwitterNumberOfPages header overrides it for the twitter-search producer. twitter-directmessage does not use it. | 1 | Integer |
| **sinceId** (filter) | The id to start after: only tweets or direct messages with a greater id are read (the since\_id of the Twitter API), for example to resume after a restart. A polling consumer starts from it and then moves on to the newest id it receives: twitter-search sends it as the since id when filterOld is on, twitter-timeline sends it when it is 1 or more, and twitter-directmessage drops the direct messages up to it when filterOld is on and it is above 1. The twitter-search producer sends it with every search unless the CamelTwitterSinceId header is set. A direct consumer does not use it. | 1 | long |
| **userIds** (filter) | Not used: no twitter-directmessage, twitter-search or twitter-timeline endpoint reads this option. |  | String |
| **httpProxyHost** (proxy) | The host name of an HTTP proxy to call the Twitter API through. When set, httpProxyPort must be set too. It overrides the httpProxyHost of the component. |  | String |
| **httpProxyPassword** (proxy) | The password of httpProxyUser on the HTTP proxy. It overrides the httpProxyPassword of the component. |  | String |
| **httpProxyPort** (proxy) | The port of the HTTP proxy, required when httpProxyHost is set. It overrides the httpProxyPort of the component. |  | Integer |
| **httpProxyUser** (proxy) | The user name to authenticate on the HTTP proxy with, together with httpProxyPassword. It overrides the httpProxyUser of the component. |  | String |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds between two polls of the consumer, or in the unit of the timeUnit option. The Twitter endpoints default to 30 seconds. | 30000 | long |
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
| **accessToken** (security) | The OAuth access token of the Twitter account that the endpoint acts as. It overrides the accessToken of the component. The four consumerKey, consumerSecret, accessToken and accessTokenSecret options are required. |  | String |
| **accessTokenSecret** (security) | The OAuth access token secret that goes with accessToken. It overrides the accessTokenSecret of the component. |  | String |
| **consumerKey** (security) | The OAuth consumer key (API key) of the Twitter app. It overrides the consumerKey of the component. The four consumerKey, consumerSecret, accessToken and accessTokenSecret options are required. |  | String |
| **consumerSecret** (security) | The OAuth consumer secret (API key secret) of the Twitter app. It overrides the consumerSecret of the component. |  | String |
| **sortById** (sort) | Whether a consumer sorts the tweets of each poll by id, so the oldest is routed first. It sorts the tweets of twitter-search and twitter-timeline consumers; the direct messages of twitter-directmessage keep the order of the Twitter API, newest first. The twitter-search producer does not sort its list. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.twitter-search.`

All 13 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **httpProxyHost** (proxy) | The host name of an HTTP proxy to call the Twitter API through, for all endpoints of the component. When set, httpProxyPort must be set too. An endpoint can override it. |  | String |
| **httpProxyPassword** (proxy) | The password of httpProxyUser on the HTTP proxy, for all endpoints of the component. An endpoint can override it. |  | String |
| **httpProxyPort** (proxy) | The port of the HTTP proxy, required when httpProxyHost is set, for all endpoints of the component. An endpoint can override it. |  | int |
| **httpProxyUser** (proxy) | The user name to authenticate on the HTTP proxy with, together with httpProxyPassword, for all endpoints of the component. An endpoint can override it. |  | String |
| **accessToken** (security) | The OAuth access token of the Twitter account that the endpoints act as, for all endpoints of the component. An endpoint can override it. |  | String |
| **accessTokenSecret** (security) | The OAuth access token secret that goes with accessToken, for all endpoints of the component. An endpoint can override it. |  | String |
| **consumerKey** (security) | The OAuth consumer key (API key) of the Twitter app, for all endpoints of the component. An endpoint can override it. The four consumerKey, consumerSecret, accessToken and accessTokenSecret options are required, here or on the endpoint. |  | String |
| **consumerSecret** (security) | The OAuth consumer secret (API key secret) of the Twitter app, for all endpoints of the component. An endpoint can override it. |  | String |

## Message Headers

The Twitter Search component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelTwitterKeywords** (common) Constant: [`TWITTER_KEYWORDS`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_KEYWORDS) | The search query that the producer uses instead of the keywords of the endpoint. |  | String |
| **CamelTwitterSearchLanguage** (common) Constant: [`TWITTER_SEARCH_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_SEARCH_LANGUAGE) | The language, as an ISO 639-1 code such as en, that the producer restricts the search to, instead of the lang option. |  | String |
| **CamelTwitterCount** (common) Constant: [`TWITTER_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_COUNT) | The number of tweets per page of results that the producer requests, instead of the count option. |  | Integer |
| **CamelTwitterNumberOfPages** (common) Constant: [`TWITTER_NUMBER_OF_PAGES`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_NUMBER_OF_PAGES) | The number of pages of results that the producer reads, instead of the numberOfPages option. |  | Integer |
| **CamelTwitterSinceId** (common) Constant: [`TWITTER_SINCEID`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_SINCEID) | The since id of the search of the producer, instead of the sinceId option: only tweets with a greater id are returned. |  | Long |
| **CamelTwitterMaxId** (common) Constant: [`TWITTER_MAXID`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_MAXID) | The max id of the search of the producer: only tweets with an id up to this one are returned, for example to page back through older tweets. |  | Long |
| **CamelTwitterEventType** (common) Constant: [`TWITTER_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-twitter/latest/org/apache/camel/component/twitter/TwitterConstants.html#TWITTER_EVENT_TYPE) | What the consumer received: STATUS for a tweet of twitter-search or twitter-timeline, DIRECT\_MESSAGE for a direct message of twitter-directmessage. |  | String |

## Message Body

The message body at each side of the Twitter Search component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`twitter4j.v1.Status`) | One tweet found by the search per exchange, with its text in getText(). |
| **Producer input** | `any` | The body is not read: the search uses the keywords of the endpoint, or of the CamelTwitterKeywords header. |
| **Producer output** | `list` (`java.util.List<twitter4j.v1.Status>`) | The tweets found, an empty List when there are none. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).