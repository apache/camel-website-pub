# Atom

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route gets a message for each new entry of an Atom feed, such as a blog or the releases of a project on GitHub. It reads RSS feeds too.

-   **Category**: Document
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 1.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/atom.md), [Quarkus](../../camel-quarkus/next/reference/extensions/atom.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-atom</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-atom-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-atom</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-atom` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (28) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Example

This route looks for new Git tags of Camel once an hour:

**Java**

```java
from("atom:https://github.com/apache/camel/tags.atom?delay=1h"
    + "&throttleEntries=false")
    .log("${body.title.orElse('')} ${body.link.orElse('')}");
```

**XML**

```xml
<route>
  <from uri="atom:https://github.com/apache/camel/tags.atom?delay=1h&amp;
             throttleEntries=false"/>
  <log message="${body.title.orElse('')} ${body.link.orElse('')}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: atom:https://github.com/apache/camel/tags.atom
      parameters:
        delay: 1h
        throttleEntries: false
      steps:
        - log:
            message: "${body.title.orElse('')} ${body.link.orElse('')}"
```

At the first start, you get all entries that are in the feed, and after that only new ones, and those that were changed.

-   **The default is twice a second.** Set `delay`, and be kind to the server.
    
-   **You get one entry for each `delay`.** With `delay=1h`, that is one entry per hour. Set `throttleEntries=false` to get all of them at once.
    

## What You Get

The body is an `Item` of the library [RSS Reader](https://github.com/w3stling/rssreader). Most of its values are a Java `Optional`, as an entry may not have them:

 
| Simple | What it is |
| --- | --- |
| `${body.title.orElse('')}` | The title |
| `${body.link.orElse('')}` | The address of its page |
| `${body.guid.orElse('')}` | Its ID |
| `${body.description.orElse('')}` | The summary, or the content when there is no summary |
| `${body.author.orElse('')}` | The name of the author |
| `${body.updated.orElse('')}` | When it was changed the last time |

The header `CamelAtomFeed` has a `List` with all entries of the feed. Turn it off with `feedHeader=false`. With `splitEntries=false`, this list is the body, and you get one message for the whole feed each time.

To work with the feed as an object of the whole feed, or to make one, use the [RSS data format](dataformats/rss-dataformat.md).

## Get Each Entry Only Once

The component remembers the date of the last entry, and skips the older ones. The entries come from the oldest to the newest, so that it does not miss one.

> **Note**
> It remembers this in memory. After a restart, you get all entries of the feed again.

When you do not want this, turn it off, and use an [Idempotent Consumer](eips/idempotentConsumer-eip.md) that keeps the IDs in a file:

**Java**

```java
from("atom:https://github.com/apache/camel/tags.atom?delay=1h"
    + "&throttleEntries=false&idempotent=false")
    .idempotentConsumer(simple("${body.guid.orElse('')}"))
        .idempotentRepository("seen")
        .log("${body.title.orElse('')}")
    .end();
```

**XML**

```xml
<route>
  <from uri="atom:https://github.com/apache/camel/tags.atom?delay=1h&amp;
             throttleEntries=false&amp;idempotent=false"/>
  <idempotentConsumer idempotentRepository="seen">
    <simple>${body.guid.orElse('')}</simple>
    <log message="${body.title.orElse('')}"/>
  </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: atom:https://github.com/apache/camel/tags.atom
      parameters:
        delay: 1h
        throttleEntries: false
        idempotent: false
      steps:
        - idempotentConsumer:
            idempotentRepository: seen
            expression:
              simple:
                expression: "${body.guid.orElse('')}"
            steps:
              - log:
                  message: "${body.title.orElse('')}"
```

```yaml
- beans:
    - name: seen
      type: org.apache.camel.support.processor.idempotent.FileIdempotentRepository
      properties:
        fileName: data/seen.dat
```

There are two differences:

-   You do not get an entry again when it was changed, as its ID stays the same. To get it, use `${body.guid.orElse('')}-${body.updated.orElse('')}`.
    
-   When your route fails for an entry, it comes again at the next poll. With the component alone, it does not.
    

The option `idempotentStrategy=repository` also looks at the ID, and keeps the last 1000 of them in memory. For your own rule, write a class that implements `org.apache.camel.component.atom.AtomIdempotentStrategy`, and use it with `idempotentStrategy=#myStrategy`.

## When Something Goes Wrong

-   **The server does not answer.** Camel logs a warning, and tries again after the next `delay`. With `bridgeErrorHandler=true`, the error goes to the error handler of your route.
    
-   **The address has parameters of its own.** Write them in the same way as the options. What the component does not know goes to the server.
    
-   **You are behind a proxy.** Start Java with its address:
    

```bash
java -Dhttps.proxyHost=proxy.example.com -Dhttps.proxyPort=3128 -jar app.jar
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Atom endpoint is configured using URI syntax:

```
atom:feedUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **feedUri** (consumer) | **Required** The URI of the feed to poll. The Atom component reads an http or https URL with the feed reader, and any other URI as a Camel resource such as file: or classpath: (classpath when there is no prefix). The RSS component opens the URI as a java.net.URL (such as http, https or file), so it needs a scheme. Query parameters that are not options of this endpoint are kept in the feed URI. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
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
| **idempotent** (filter) | Whether to skip the entries that were routed already, when splitEntries=true. The idempotentStrategy option sets how such an entry is recognized; the default strategy compares the updated date (the published date when there is none) with that of the last routed entry, kept in memory. | true | boolean |
| **idempotentRepository** (filter) | The IdempotentRepository that stores the ids (the atom:id) of the routed entries, for idempotentStrategy=repository. Without it, an in-memory repository of 1000 ids is used. The default strategy does not use it. |  | IdempotentRepository |
| **idempotentStrategy** (filter (advanced)) | 

How an entry that was routed already is recognized, when idempotent=true. default skips an entry whose updated date (the published date when it has none) is older than that of the last routed entry, or is the same and the entry with this id (the atom:id, else its link) was routed already; an entry without a date is always routed. repository skips an entry whose id (the atom:id) is in the idempotentRepository; an entry without an id is always routed. A custom org.apache.camel.component.atom.AtomIdempotentStrategy can be referred to with the # notation.

Enum values:

-   default
    
-   repository
    





 | default | AtomIdempotentStrategy |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.atom.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Atom component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAtomFeed** (consumer) Constant: [`ATOM_FEED`](https://javadoc.io/doc/org.apache.camel/camel-atom/latest/org/apache/camel/component/atom/AtomConstants.html#ATOM_FEED) | The List of all the entries (com.apptasticsoftware.rssreader.Item) of the polled feed. Not set when feedHeader=false. |  | List |

## Message Body

The message body at each side of the Atom component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.apptasticsoftware.rssreader.Item`) | 
One entry of the feed, a com.apptasticsoftware.rssreader.Item with its title, link, author, dates and content; with splitEntries=false the List of all the entries, empty for a feed without entries. The CamelAtomFeed header carries the List of the entries unless feedHeader=false.

-   With `splitEntries=false`: `list` (`java.util.List`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).