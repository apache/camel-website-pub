# Ehcache

**Since Camel 2.18**

**Both producer and consumer are supported**

The Ehcache component enables you to perform caching operations using Ehcache 3 as the Cache Implementation.

The Cache consumer is an event based consumer and can be used to listen and respond to specific cache activities.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ehcache</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

ehcache://cacheName\[?options\]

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

The Ehcache component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheManager** (common) | The Ehcache CacheManager to use. It takes precedence over cacheManagerConfiguration and configurationUri. Camel neither initializes nor closes it, so it must be initialized before the routes start. |  | CacheManager |
| **cacheManagerConfiguration** (common) | The Ehcache Configuration from which Camel creates the CacheManager, which Camel initializes and closes. Endpoints with the same Configuration share the CacheManager. Used when cacheManager is not set, and takes precedence over configurationUri. |  | Configuration |
| **configurationUri** (common) | The location of an Ehcache XML configuration file from which Camel creates the CacheManager, which Camel initializes and closes. It is loaded from the classpath by default; use the file: or http: prefix for another location. Endpoints with the same file share the CacheManager. Used when neither cacheManager nor cacheManagerConfiguration is set. Without these three options, the endpoints share one CacheManager with the default settings of Ehcache. |  | String |
| **createCacheIfNotExist** (common) | Whether to create the cache when the CacheManager has no cache of that name. The cache is created with its CacheConfiguration in configurations, else with the configuration option, else with an on-heap tier and no size limit. When false and the cache does not exist, the producer or consumer fails to start. | true | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **eventFiring** (consumer) | 
How Ehcache fires the cache events to the consumer: ASYNCHRONOUS, so the thread that changed the cache does not wait, or SYNCHRONOUS, so the thread that changed the cache waits until the route has processed the event.

Enum values:

-   ASYNCHRONOUS
    
-   SYNCHRONOUS
    





 | ASYNCHRONOUS | EventFiring |
| **eventOrdering** (consumer) | 

The ordering of the cache events that the consumer receives: ORDERED keeps the order in which the events of each key occurred, UNORDERED may deliver them out of order.

Enum values:

-   UNORDERED
    
-   ORDERED
    





 | ORDERED | EventOrdering |
| **eventTypes** (consumer) | 

The types of the cache events that the consumer receives, separated by comma. When not set, the consumer receives all of them.

Enum values:

-   EVICTED
    
-   EXPIRED
    
-   REMOVED
    
-   CREATED
    
-   UPDATED
    





 |  | String |
| **action** (producer) | 

The default cache action of the producer. The CamelEhcacheAction header takes precedence. When neither is set, the exchange fails.

Enum values:

-   CLEAR
    
-   PUT
    
-   PUT\_ALL
    
-   PUT\_IF\_ABSENT
    
-   GET
    
-   GET\_ALL
    
-   REMOVE
    
-   REMOVE\_ALL
    
-   REPLACE
    





 |  | String |
| **key** (producer) | The default key of the cache entry for PUT, PUT\_IF\_ABSENT, GET, REMOVE and REPLACE. The CamelEhcacheKey header takes precedence. Like the header, it is converted to the key type of the cache. |  | Object |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The CacheConfiguration (key and value types, ResourcePools, expiry) used to create a cache that the CacheManager does not have, when createCacheIfNotExist is true and configurations has no entry for the cache name. Its key and value types are used when keyType and valueType are not set. |  | CacheConfiguration |
| **configurations** (advanced) | The CacheConfigurations by cache name, used to create a cache that the CacheManager does not have, when createCacheIfNotExist is true. The entry of the cache name takes precedence over the configuration option, and its key and value types are used when keyType and valueType are not set. |  | Map |
| **keyType** (advanced) | The fully qualified class name of the keys of the cache, such as java.lang.String. The producer converts the keys to the key type of the cache. When not set, the key type of the CacheConfiguration of the cache is used, else the key type of the cache that the CacheManager already has, else java.lang.Object. The cache is looked up with this type: it must be the key type of a cache that the CacheManager already has, or the producer or consumer fails to start. |  | String |
| **valueType** (advanced) | The fully qualified class name of the values of the cache, such as java.lang.String. The producer converts the values (the message body or the CamelEhcacheValue header) to the value type of the cache. When not set, the value type of the CacheConfiguration of the cache is used, else the value type of the cache that the CacheManager already has, else java.lang.Object. The cache is looked up with this type: it must be the value type of a cache that the CacheManager already has, or the producer or consumer fails to start. |  | String |

## Endpoint Options

The Ehcache endpoint is configured using URI syntax:

ehcache:cacheName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheName** (common) | **Required** The name (alias) of the cache in the CacheManager. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheManager** (common) | The Ehcache CacheManager to use. It takes precedence over cacheManagerConfiguration and configurationUri. Camel neither initializes nor closes it, so it must be initialized before the routes start. |  | CacheManager |
| **cacheManagerConfiguration** (common) | The Ehcache Configuration from which Camel creates the CacheManager, which Camel initializes and closes. Endpoints with the same Configuration share the CacheManager. Used when cacheManager is not set, and takes precedence over configurationUri. |  | Configuration |
| **configurationUri** (common) | The location of an Ehcache XML configuration file from which Camel creates the CacheManager, which Camel initializes and closes. It is loaded from the classpath by default; use the file: or http: prefix for another location. Endpoints with the same file share the CacheManager. Used when neither cacheManager nor cacheManagerConfiguration is set. Without these three options, the endpoints share one CacheManager with the default settings of Ehcache. |  | String |
| **createCacheIfNotExist** (common) | Whether to create the cache when the CacheManager has no cache of that name. The cache is created with its CacheConfiguration in configurations, else with the configuration option, else with an on-heap tier and no size limit. When false and the cache does not exist, the producer or consumer fails to start. | true | boolean |
| **eventFiring** (consumer) | 
How Ehcache fires the cache events to the consumer: ASYNCHRONOUS, so the thread that changed the cache does not wait, or SYNCHRONOUS, so the thread that changed the cache waits until the route has processed the event.

Enum values:

-   ASYNCHRONOUS
    
-   SYNCHRONOUS
    





 | ASYNCHRONOUS | EventFiring |
| **eventOrdering** (consumer) | 

The ordering of the cache events that the consumer receives: ORDERED keeps the order in which the events of each key occurred, UNORDERED may deliver them out of order.

Enum values:

-   UNORDERED
    
-   ORDERED
    





 | ORDERED | EventOrdering |
| **eventTypes** (consumer) | 

The types of the cache events that the consumer receives, separated by comma. When not set, the consumer receives all of them.

Enum values:

-   EVICTED
    
-   EXPIRED
    
-   REMOVED
    
-   CREATED
    
-   UPDATED
    





 |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **action** (producer) | 

The default cache action of the producer. The CamelEhcacheAction header takes precedence. When neither is set, the exchange fails.

Enum values:

-   CLEAR
    
-   PUT
    
-   PUT\_ALL
    
-   PUT\_IF\_ABSENT
    
-   GET
    
-   GET\_ALL
    
-   REMOVE
    
-   REMOVE\_ALL
    
-   REPLACE
    





 |  | String |
| **key** (producer) | The default key of the cache entry for PUT, PUT\_IF\_ABSENT, GET, REMOVE and REPLACE. The CamelEhcacheKey header takes precedence. Like the header, it is converted to the key type of the cache. |  | Object |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **configuration** (advanced) | The CacheConfiguration (key and value types, ResourcePools, expiry) used to create a cache that the CacheManager does not have, when createCacheIfNotExist is true and configurations has no entry for the cache name. Its key and value types are used when keyType and valueType are not set. |  | CacheConfiguration |
| **configurations** (advanced) | The CacheConfigurations by cache name, used to create a cache that the CacheManager does not have, when createCacheIfNotExist is true. The entry of the cache name takes precedence over the configuration option, and its key and value types are used when keyType and valueType are not set. |  | Map |
| **keyType** (advanced) | The fully qualified class name of the keys of the cache, such as java.lang.String. The producer converts the keys to the key type of the cache. When not set, the key type of the CacheConfiguration of the cache is used, else the key type of the cache that the CacheManager already has, else java.lang.Object. The cache is looked up with this type: it must be the key type of a cache that the CacheManager already has, or the producer or consumer fails to start. |  | String |
| **valueType** (advanced) | The fully qualified class name of the values of the cache, such as java.lang.String. The producer converts the values (the message body or the CamelEhcacheValue header) to the value type of the cache. When not set, the value type of the CacheConfiguration of the cache is used, else the value type of the cache that the CacheManager already has, else java.lang.Object. The cache is looked up with this type: it must be the value type of a cache that the CacheManager already has, or the producer or consumer fails to start. |  | String |

## Message Headers

The Ehcache component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelEhcacheAction** (common) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#ACTION) | The cache action to perform: CLEAR, PUT, PUT\_ALL, PUT\_IF\_ABSENT, GET, GET\_ALL, REMOVE, REMOVE\_ALL or REPLACE. It takes precedence over the action option. |  | String |
| **CamelEhcacheActionHasResult** (common) Constant: [`ACTION_HAS_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#ACTION_HAS_RESULT) | Set by the producer: true when the action returned a value, which is the value of the key in the body for GET, the Map in the body for GET\_ALL (also when empty), and the previous value of the key in the CamelEhcacheOldValue header for PUT\_IF\_ABSENT and for REPLACE without that header. |  | Boolean |
| **CamelEhcacheActionSucceeded** (common) Constant: [`ACTION_SUCCEEDED`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#ACTION_SUCCEEDED) | Set by the producer: false when the action left the cache as it was: a REMOVE or REPLACE with the CamelEhcacheOldValue header when the key was not mapped to that value, a REPLACE without that header when the key had no value, and a PUT\_IF\_ABSENT when the key already had a value; true otherwise, also when GET found no value. |  | Boolean |
| **CamelEhcacheKey** (common) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#KEY) | The key of the cache entry. The producer uses it for PUT, PUT\_IF\_ABSENT, GET, REMOVE and REPLACE, converted to the key type of the cache, and it takes precedence over the key option. The consumer sets it to the key of the entry of the event. |  | Object |
| **CamelEhcacheKeys** (common) Constant: [`KEYS`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#KEYS) | The keys for GET\_ALL and REMOVE\_ALL, converted to the key type of the cache. When not set, these actions use no key. |  | Set |
| **CamelEhcacheValue** (common) Constant: [`VALUE`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#VALUE) | The value to store for PUT, PUT\_IF\_ABSENT and REPLACE, or the Map of the entries for PUT\_ALL. It takes precedence over the message body, and is converted to the value type of the cache (the keys and values of the Map to the key and value types). |  | Object |
| **CamelEhcacheOldValue** (common) Constant: [`OLD_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#OLD_VALUE) | For REMOVE and REPLACE, the value that the key must be mapped to for the entry to be removed or replaced, converted to the value type of the cache. The producer sets it to the value the key already had for PUT\_IF\_ABSENT (which then stores nothing), and to the replaced value for REPLACE without this header. The consumer sets it to the value of the entry before the event, null for CREATED. |  | Object |
| **CamelEhcacheEventType** (common) Constant: [`EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-ehcache/latest/org/apache/camel/component/ehcache/EhcacheConstants.html#EVENT_TYPE) | 
The type of the cache event that the consumer received: CREATED, UPDATED, REMOVED, EXPIRED or EVICTED.

Enum values:

-   EVICTED
    
-   EXPIRED
    
-   REMOVED
    
-   CREATED
    
-   UPDATED
    





 |  | EventType |

## Message Body

The message body at each side of the Ehcache component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The new value of the entry, as it was put, with the key in the CamelEhcacheKey header, the event in CamelEhcacheEventType and the previous value in CamelEhcacheOldValue. A REMOVED, EXPIRED or EVICTED event has no body. |
| **Producer input** | `any` | The value to store for PUT, PUT\_IF\_ABSENT and REPLACE, converted to the valueType when set, and a Map of the entries for PUT\_ALL, unless the CamelEhcacheValue header gives it. The value is stored as it is: a stream is read once, so convert it to text or bytes first. The other actions do not use the body. |
| **Producer output** | `unknown` | 
By the action, which the CamelEhcacheAction header can set: the value of the key for GET, or the body as it was when the key is not in the cache, and for GET\_ALL a Map of the keys in the CamelEhcacheKeys header to their values, null for a key not found. The other actions keep the body; PUT\_IF\_ABSENT and REPLACE put the previous value in the CamelEhcacheOldValue header.

-   With `action=GET_ALL`: `map` (`java.util.Map`)
    
-   With `action=PUT`: `unchanged`
    
-   With `action=PUT_ALL`: `unchanged`
    
-   With `action=PUT_IF_ABSENT`: `unchanged`
    
-   With `action=REPLACE`: `unchanged`
    
-   With `action=REMOVE`: `unchanged`
    
-   With `action=REMOVE_ALL`: `unchanged`
    
-   With `action=CLEAR`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Examples

### Using the cache in a route

The producer runs the action of the `CamelEhcacheAction` header (or of the `action` option) with the key of the `CamelEhcacheKey` header. A PUT stores the message body. A GET sets the value as the message body, and the header `CamelEhcacheActionHasResult` tells whether the key was found:

```yaml
- route:
    from:
      uri: direct:save-order
      steps:
        - setHeader:
            name: CamelEhcacheAction
            expression:
              constant:
                expression: PUT
        - setHeader:
            name: CamelEhcacheKey
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: ehcache:orders
- route:
    from:
      uri: direct:find-order
      steps:
        - setHeader:
            name: CamelEhcacheAction
            expression:
              constant:
                expression: GET
        - setHeader:
            name: CamelEhcacheKey
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: ehcache:orders
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelEhcacheActionHasResult}"
                steps:
                  - log:
                      message: "Order ${header.orderId} from the cache: ${body}"
            otherwise:
              steps:
                - log:
                    message: "Order ${header.orderId} is not in the cache"
```

> **Note**
> Endpoints without a `cacheManager`, `cacheManagerConfiguration` or `configurationUri` share one `CacheManager` per component. `ehcache:orders?action=PUT` and `ehcache:orders?action=GET` use the same cache, and all endpoints for the same cache name must use the same `keyType` and `valueType`. A cache created on demand has no size limit; use a cache configuration or `configurationUri` to bound it or to set an expiry.

The consumer receives cache events for caches created on demand in the shared manager. In this example, both endpoints use the same `ehcache.xml` for a custom capacity or expiry:

```yaml
- route:
    from:
      uri: direct:save-order
      steps:
        - setHeader:
            name: CamelEhcacheKey
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: ehcache:orders
            parameters:
              configurationUri: classpath:ehcache.xml
              action: PUT
- route:
    from:
      uri: ehcache:orders
      parameters:
        configurationUri: classpath:ehcache.xml
        eventTypes: CREATED
      steps:
        - log:
            message: "New order ${header.CamelEhcacheKey}: ${body}"
```

The `ehcache.xml` file configures the cache:

```xml
<config xmlns="http://www.ehcache.org/v3">
  <cache alias="orders">
    <heap unit="entries">1000</heap>
  </cache>
</config>
```

### Ehcache based idempotent repository example:

_Java-only: programmatic CacheManager and idempotent repository configuration_

```java
CacheManager manager = CacheManagerBuilder.newCacheManager(new XmlConfiguration("ehcache.xml"));
EhcacheIdempotentRepository repo = new EhcacheIdempotentRepository(manager, "idempotent-cache");

from("direct:in")
    .idempotentConsumer(header("messageId"), repo)
    .to("mock:out");
```

### Ehcache based aggregation repository example:

_Java-only: full test class with aggregation repository configuration_

```java
public class EhcacheAggregationRepositoryRoutesTest extends CamelTestSupport {
    private static final String ENDPOINT_MOCK = "mock:result";
    private static final String ENDPOINT_DIRECT = "direct:one";
    private static final int[] VALUES = generateRandomArrayOfInt(10, 0, 30);
    private static final int SUM = IntStream.of(VALUES).reduce(0, (a, b) -> a + b);
    private static final String CORRELATOR = "CORRELATOR";

    @EndpointInject(ENDPOINT_MOCK)
    private MockEndpoint mock;

    @Produce(uri = ENDPOINT_DIRECT)
    private ProducerTemplate producer;

    @Test
    public void checkAggregationFromOneRoute() throws Exception {
        mock.expectedMessageCount(VALUES.length);
        mock.expectedBodiesReceived(SUM);

        IntStream.of(VALUES).forEach(
            i -> producer.sendBodyAndHeader(i, CORRELATOR, CORRELATOR)
        );

        mock.assertIsSatisfied();
    }

    private Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (oldExchange == null) {
            return newExchange;
        } else {
            Integer n = newExchange.getIn().getBody(Integer.class);
            Integer o = oldExchange.getIn().getBody(Integer.class);
            Integer v = (o == null ? 0 : o) + (n == null ? 0 : n);

            oldExchange.getIn().setBody(v, Integer.class);

            return oldExchange;
        }
    }

    @Override
    protected RoutesBuilder createRouteBuilder() throws Exception {
        return new RouteBuilder() {
            @Override
            public void configure() throws Exception {
                from(ENDPOINT_DIRECT)
                    .routeId("AggregatingRouteOne")
                    .aggregate(header(CORRELATOR))
                    .aggregationRepository(createAggregateRepository())
                    .aggregationStrategy(EhcacheAggregationRepositoryRoutesTest.this::aggregate)
                    .completionSize(VALUES.length)
                        .to("log:org.apache.camel.component.ehcache.processor.aggregate.level=INFO&showAll=true&mulltiline=true")
                        .to(ENDPOINT_MOCK);
            }
        };
    }

    protected EhcacheAggregationRepository createAggregateRepository() throws Exception {
        CacheManager cacheManager = CacheManagerBuilder.newCacheManager(new XmlConfiguration("ehcache.xml"));
        cacheManager.init();

        EhcacheAggregationRepository repository = new EhcacheAggregationRepository();
        repository.setCacheManager(cacheManager);
        repository.setCacheName("aggregate");

        return repository;
    }
}
```