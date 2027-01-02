# RSS

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route gets a message for each entry of an RSS feed, such as the news of a website.

-   **Category**: Document
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/rss.md), [Quarkus](../../camel-quarkus/next/reference/extensions/rss.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-rss</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-rss-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-rss</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-rss` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (27) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Example

This route reads a feed once an hour, and logs each entry that it has not seen before:

**Java**

```java
from("rss:https://example.com/news.xml?delay=1h&throttleEntries=false")
    .idempotentConsumer(simple("${body.entries[0].uri}"))
        .idempotentRepository("seen")
        .log("New: ${body.entries[0].title}")
    .end();
```

**XML**

```xml
<route>
  <from uri="rss:https://example.com/news.xml?delay=1h&amp;
             throttleEntries=false"/>
  <idempotentConsumer idempotentRepository="seen">
    <simple>${body.entries[0].uri}</simple>
    <log message="New: ${body.entries[0].title}"/>
  </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: rss:https://example.com/news.xml
      parameters:
        delay: 1h
        throttleEntries: false
      steps:
        - idempotentConsumer:
            idempotentRepository: seen
            expression:
              simple:
                expression: "${body.entries[0].uri}"
            steps:
              - log:
                  message: "New: ${body.entries[0].title}"
```

It needs a place to remember the entries. This bean keeps them in a file, so that they are still known after a restart:

```yaml
- beans:
    - name: seen
      type: org.apache.camel.support.processor.idempotent.FileIdempotentRepository
      properties:
        fileName: data/seen.dat
```

Three things are different from what you may expect:

-   **All entries come again.** A feed has the last 10 or 20 entries, and the component does not remember which ones you already have. So use an [Idempotent Consumer](eips/idempotentConsumer-eip.md), as in this example.
    
-   **The default is twice a second.** Set `delay`, and be kind to the server.
    
-   **You get one entry for each `delay`.** With `delay=1h`, that is one entry per hour. Set `throttleEntries=false` to get all of them at once.
    

> **Tip**
> The [Atom](atom-component.md) component reads RSS feeds too, and remembers the entries while your application runs.

## What You Get

The body is a `SyndFeed` of the library [ROME](https://rometools.github.io/rome/). It is a copy of the feed with only one entry:

 
| Simple | What it is |
| --- | --- |
| `${body.entries[0].title}` | The title of the entry |
| `${body.entries[0].link}` | The address of its page |
| `${body.entries[0].uri}` | Its ID, which is the `guid` in the feed |
| `${body.entries[0].description.value}` | The text, often as HTML. Empty when the feed has none, so write `${body.entries[0].description?.value}` |
| `${body.entries[0].publishedDate}` | When it was published |
| `${body.title}` | The title of the whole feed |

The header `CamelRssFeed` has the whole feed, with all entries. Turn it off with `feedHeader=false`.

-   With `splitEntries=false`, you get one message for the whole feed.
    
-   The last entry of the feed comes first. This is normally the oldest one. Set `sortEntries=true` when the feed has another order.
    
-   To work with the feed as XML, or to make a feed, use the [RSS data format](dataformats/rss-dataformat.md).
    

### Choose Entries

This route only takes the entries with _Camel_ in the title:

**Java**

```java
from("rss:https://example.com/news.xml?delay=1h&throttleEntries=false")
    .filter(simple("${body.entries[0].title} contains 'Camel'"))
        .to("seda:camelNews")
    .end();
```

**XML**

```xml
<route>
  <from uri="rss:https://example.com/news.xml?delay=1h&amp;
             throttleEntries=false"/>
  <filter>
    <simple>${body.entries[0].title} contains 'Camel'</simple>
    <to uri="seda:camelNews"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: rss:https://example.com/news.xml
      parameters:
        delay: 1h
        throttleEntries: false
      steps:
        - filter:
            expression:
              simple:
                expression: "${body.entries[0].title} contains 'Camel'"
            steps:
              - to:
                  uri: seda:camelNews
```

## When Something Goes Wrong

-   **The server does not answer.** Camel logs a warning, and tries again after the next `delay`. Your route gets nothing. With `bridgeErrorHandler=true`, the error goes to the error handler of your route.
    
-   **The route fails for an entry.** In the example, the idempotent consumer then forgets this entry, so it comes again at the next poll.
    
-   **The address has parameters of its own**, such as `?category=java`. Write them in the same way as the options. What the component does not know goes to the server.
    

## Use a Proxy

Both the RSS and the Atom component use the proxy of the Java settings:

```bash
java -Dhttps.proxyHost=proxy.example.com -Dhttps.proxyPort=3128 -jar app.jar
```

The http component has more settings, such as a login for the proxy. Read the feed with it, and then turn it into a `SyndFeed`. The body then has all entries:

**Java**

```java
from("timer:news?period=1h")
    .to("https:example.com/news.xml?proxyHost=proxy.example.com"
        + "&proxyPort=3128")
    .unmarshal().rss()
    .log("${body.entries.size} entries");
```

**XML**

```xml
<route>
  <from uri="timer:news?period=1h"/>
  <to uri="https:example.com/news.xml?proxyHost=proxy.example.com&amp;
           proxyPort=3128"/>
  <unmarshal>
    <rss/>
  </unmarshal>
  <log message="${body.entries.size} entries"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:news
      parameters:
        period: 1h
      steps:
        - to:
            uri: https:example.com/news.xml
            parameters:
              proxyHost: proxy.example.com
              proxyPort: 3128
        - unmarshal:
            rss: {}
        - log:
            message: "${body.entries.size} entries"
```

See [HTTP](http-component.md) for the login of the proxy.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The RSS endpoint is configured using URI syntax:

```
rss:feedUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **feedUri** (consumer) | **Required** The URI of the feed to poll. The Atom component reads an http or https URL with the feed reader, and any other URI as a Camel resource such as file: or classpath: (classpath when there is no prefix). The RSS component opens the URI as a java.net.URL (such as http, https or file), so it needs a scheme. Query parameters that are not options of this endpoint are kept in the feed URI. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectTimeout** (consumer) | The timeout in milliseconds to connect to the server of the feed. 0 or less uses the default of the JVM, which is no timeout unless the sun.net.client.defaultConnectTimeout system property is set. | 30000 | int |
| **readTimeout** (consumer) | The timeout in milliseconds to wait for data from the server of the feed once connected. 0 or less uses the default of the JVM, which is no timeout unless the sun.net.client.defaultReadTimeout system property is set. | 30000 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **sortEntries** (consumer) | Whether to sort the entries of the feed so the oldest comes first. With splitEntries=true the entries are then routed from the oldest to the newest updated date (the published date for an entry without an updated date). Without sorting, Atom routes them from the oldest to the newest published date (Atom with idempotent=true and the default idempotentStrategy always sorts), and RSS routes them from the last entry of the feed document to the first. With splitEntries=false, Atom sorts the List in the body from the oldest to the newest published date instead of the newest first, and RSS does not sort. | false | boolean |
| **splitEntries** (consumer) | Whether to route each entry of the feed as its own message. The body is then the entry: an Item of RSS Reader (com.apptasticsoftware.rssreader.Item) for Atom, a copy of the ROME SyndFeed that holds only this entry for RSS. When false, each poll routes one message with the whole feed as body (the List of all the Items for Atom, the SyndFeed for RSS), and throttleEntries and the idempotent options of Atom do not apply. RSS has no idempotent check: each read of the feed routes all its entries, also those routed before. | true | boolean |
| **throttleEntries** (consumer) | Whether each poll routes at most one entry, when splitEntries=true. The next poll routes the next entry of the same read of the feed, and the feed is read again only after all its entries were routed; entries that the idempotent check of Atom skips do not count. When false, each poll reads the feed and routes all its entries (for Atom, those that pass the idempotent check). | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **feedHeader** (advanced) | Whether to set the whole feed in a header of each message: the List of all the entries in the CamelAtomFeed header for Atom, the ROME SyndFeed in the CamelRssFeed header for RSS. | true | boolean |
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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.rss.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The RSS component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelRssFeed** (consumer) Constant: [`RSS_FEED`](https://javadoc.io/doc/org.apache.camel/camel-rss/latest/org/apache/camel/component/rss/RssConstants.html#RSS_FEED) | The whole feed of the poll, a ROME SyndFeed with all its entries, also when the body holds only one entry (splitEntries=true; with sortEntries=true the entries are then in the sorted order). Not set when feedHeader=false. |  | Object |

## Message Body

The message body at each side of the RSS component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.rometools.rome.feed.synd.SyndFeed`) | A ROME SyndFeed: with splitEntries (the default) a copy of the feed with the one entry in its entries, with splitEntries=false the whole feed with all its entries. The CamelRssFeed header carries the whole feed unless feedHeader=false. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).