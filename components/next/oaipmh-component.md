# OAI-PMH

**Since Camel 3.5**

**Both producer and consumer are supported**

The OAI-PMH component is used for harvest OAI-PMH data providers. It allows doing requests to OAI-PMH endpoints using all verbs supported by the protocol.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-oaipmh</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

oaipmh:baseUrl\[?options\]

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

The OAI-PMH component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Endpoint Options

The OAI-PMH endpoint is configured using URI syntax:

oaipmh:baseUrl

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **baseUrl** (common) | **Required** The base URL of the OAI-PMH repository to send the requests to, for example localhost:8080/oai/request. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **from** (common) | The lower bound (from argument) for datestamp-based selective harvesting, as a UTC date (YYYY-MM-DD) or date-time without milliseconds (YYYY-MM-DDThh:mm:ssZ), such as 2020-01-31 or 2020-01-31T00:00:00Z. Timezone offsets are not accepted. |  | String |
| **identifier** (common) | The unique identifier of the item to request. Used by GetRecord (required) and ListMetadataFormats (optional). Not sent with Identify, ListRecords, ListIdentifiers or ListSets. |  | String |
| **metadataPrefix** (common) | The metadataPrefix argument: the metadata format of the returned records, such as oai\_dc. Used by the ListRecords, ListIdentifiers and GetRecord verbs; not sent with the Identify, ListMetadataFormats and ListSets verbs. | oai\_dc | String |
| **set** (common) | The setSpec of the set to harvest, for set-based selective harvesting. Not sent with the Identify, ListMetadataFormats and ListSets verbs. |  | String |
| **until** (common) | The upper bound (until argument) for datestamp-based selective harvesting, as a UTC date (YYYY-MM-DD) or date-time without milliseconds (YYYY-MM-DDThh:mm:ssZ), such as 2020-12-31 or 2020-12-31T23:59:59Z. Timezone offsets are not accepted. |  | String |
| **verb** (common) | 
The OAI-PMH verb (request type): ListRecords, ListIdentifiers, GetRecord, Identify, ListMetadataFormats or ListSets.

Enum values:

-   ListRecords
    
-   ListIdentifiers
    
-   GetRecord
    
-   Identify
    
-   ListMetadataFormats
    
-   ListSets
    





 | ListRecords | String |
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
| **onlyFirst** (producer) | Whether to make only one request and return its response, with the resumption token for the next page in the CamelOaiPmhResumptionToken header when more data is available. Otherwise the producer follows the resumption tokens and returns the responses of all the pages. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **httpHeaders** (advanced) | Custom HTTP headers to send with each request to the OAI-PMH repository, for example for Authorization or Accept-Language. This is a multi-value option with prefix: httpHeader. |  | Map |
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
| **ignoreSSLWarnings** (security) | Ignore SSL certificate warnings. | false | boolean |
| **ssl** (security) | Causes the defined url to make an https request. | false | boolean |

## Message Headers

The OAI-PMH component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOaiPmhResumptionToken** (producer) Constant: [`RESUMPTION_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#RESUMPTION_TOKEN) | The resumption token for the next page, set on the result when onlyFirst is enabled and the repository has more data. Set it on the incoming message to continue a harvest from that token. |  | String |
| **CamelOaiPmhUrl** (producer) Constant: [`URL`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#URL) | The base URL of the OAI-PMH repository to send the request to, overriding the endpoint URL. |  | String |
| **CamelOaiPmhEndpointUrl** (producer) Constant: [`ENDPOINT_URL`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#ENDPOINT_URL) | The base URL of the OAI-PMH repository to send the request to, overriding the endpoint URL and CamelOaiPmhUrl when both are set. |  | String |
| **CamelOaiPmhVerb** (producer) Constant: [`VERB`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#VERB) | 
The OAI-PMH verb (request type): ListRecords, ListIdentifiers, GetRecord, Identify, ListMetadataFormats or ListSets.

Enum values:

-   ListRecords
    
-   ListIdentifiers
    
-   GetRecord
    
-   Identify
    
-   ListMetadataFormats
    
-   ListSets
    





 |  | String |
| **CamelOaiPmhMetadataPrefix** (producer) Constant: [`METADATA_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#METADATA_PREFIX) | The metadataPrefix argument: the metadata format of the returned records, such as oai\_dc. |  | String |
| **CamelOaiPmhOnlyFirst** (producer) Constant: [`ONLY_FIRST`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#ONLY_FIRST) | Whether to make only one request and return its response, with the resumption token for the next page in the CamelOaiPmhResumptionToken header when more data is available. |  | Boolean |
| **CamelOaiPmhUntil** (producer) Constant: [`UNTIL`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#UNTIL) | The upper bound (until argument) for datestamp-based selective harvesting, as a UTC date and time such as 2020-12-31T23:59:59Z or a date such as 2020-12-31. Timezone offsets are not accepted. |  | String |
| **CamelOaiPmhFrom** (producer) Constant: [`FROM`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#FROM) | The lower bound (from argument) for datestamp-based selective harvesting, as a UTC date and time such as 2020-01-31T00:00:00Z or a date such as 2020-01-31. Timezone offsets are not accepted. |  | String |
| **CamelOaiPmhSet** (producer) Constant: [`SET`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#SET) | The setSpec of the set to harvest, for set-based selective harvesting. |  | String |
| **CamelOaiPmhIdentifier** (producer) Constant: [`IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#IDENTIFIER) | The unique identifier of the item to request. Used by GetRecord (required) and ListMetadataFormats (optional). |  | String |
| **CamelOaiPmhHttpHeaders** (producer) Constant: [`HTTP_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-oaipmh/latest/org/apache/camel/oaipmh/component/model/OAIPMHConstants.html#HTTP_HEADERS) | Custom HTTP headers to send with the request, replacing the httpHeader.\* headers of the endpoint. |  | Map |

## Message Body

The message body at each side of the OAI-PMH component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`), as xml | The XML response of one OAI-PMH request as a String: one message per page, following the resumption tokens until the last page. |
| **Producer input** | `any` | The body is not read: the request comes from the options, which the CamelOaiPmh headers override. |
| **Producer output** | `list` (`java.util.List`) | A List of Strings, the XML response of each page of the request until the last; with onlyFirst only the first page, and the token for the next page in the CamelOaiPmhResumptionToken header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The OAI-PMH component supports both consumer and producer endpoints.

### Producer Example

The following is a basic example of how to send a request to an OAI-PMH Server.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start").to("oaipmh:baseUrlRepository/oai/request");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="oaipmh:baseUrlRepository/oai/request"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: oaipmh:baseUrlRepository/oai/request
```

The result is a set of pages in XML format with all the records of the consulted repository.

### Consumer Example

The following is a basic example of how to receive all messages from an OAI-PMH Server.

The consumer uses the `ScheduledPollConsumer` pattern. On each scheduled poll, it fetches one page from the OAI-PMH server (following resumption tokens across successive polls). After a full pass through all pages, the harvester resets and the next poll re-harvests from the same `from` date, ensuring that records added since the last pass are not missed. With the default `delay` of 500 ms, this means the full repository is re-harvested every pass; consider raising `delay` or using an Idempotent Consumer to avoid reprocessing records already seen.

-   Java
    
-   XML
    
-   YAML
    

```java
from("oaipmh:baseUrlRepository/oai/request")
    .to("mock:result");
```

```xml
<route>
  <from uri="oaipmh:baseUrlRepository/oai/request"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: oaipmh:baseUrlRepository/oai/request
      steps:
        - to:
            uri: mock:result
```

## More Information

For more details see the [OAI-PMH documentation](http://www.openarchives.org/pmh/).