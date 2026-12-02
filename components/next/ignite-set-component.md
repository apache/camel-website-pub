# Ignite Sets

**Since Camel 2.17**

**Only producer is supported**

The Ignite Sets endpoint is one of camel-ignite endpoints that allows you to interact with [Ignite Set data structures](https://apacheignite.readme.io/docs/queue-and-set).

`ADD`, `CONTAINS`, `REMOVE` and `RETAIN_ALL` use the body as the element, and fail without a body. The operation is the `operation` option, or the `CamelIgniteSetsOperation` header; without either, the producer fails.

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

The Ignite Sets component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Ignite Sets endpoint is configured using URI syntax:

ignite-set:name

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the IgniteSet. It is created with configuration when it does not exist. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The CollectionConfiguration of the set when this endpoint creates it, such as the cache mode, backups and collocation. Its properties can also be set with configuration.xyz=123 options, such as configuration.backups=1. Ignored when the set exists. |  | CollectionConfiguration |
| **operation** (producer) | 
The set operation to invoke. The CamelIgniteSetsOperation header overrides it; with neither, the producer fails.

Enum values:

-   CONTAINS
    
-   ADD
    
-   SIZE
    
-   REMOVE
    
-   ITERATOR
    
-   CLEAR
    
-   RETAIN\_ALL
    
-   ARRAY
    





 |  | IgniteSetOperation |
| **propagateIncomingBodyIfNoReturnValue** (producer) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **treatCollectionsAsCacheObjects** (producer) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Ignite Sets component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteSetsOperation** (producer) Constant: [`IGNITE_SETS_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_SETS_OPERATION) | 
The set operation to invoke, overriding the operation option.

Enum values:

-   CONTAINS
    
-   ADD
    
-   SIZE
    
-   REMOVE
    
-   ITERATOR
    
-   CLEAR
    
-   RETAIN\_ALL
    
-   ARRAY
    





 |  | IgniteSetOperation |

## Message Body

The message body at each side of the Ignite Sets component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | ADD, CONTAINS, REMOVE and RETAIN\_ALL use the body as the element, and a Collection as several elements unless treatCollectionsAsCacheObjects=true; no body fails them. SIZE, ITERATOR, ARRAY and CLEAR do not use the body. The operation is the operation option or the CamelIgniteSetsOperation header; with neither the producer fails. |
| **Producer output** | `value`, `iterator`, `list` or `unchanged` | true or false for ADD, CONTAINS, REMOVE and RETAIN\_ALL (whether the set changed, or holds the element), the number of elements for SIZE, an Iterator for ITERATOR and an Object array for ARRAY. CLEAR leaves the body.
-   With `operation=ADD`: `value` (`java.lang.Boolean`)
    
-   With `operation=CONTAINS`: `value` (`java.lang.Boolean`)
    
-   With `operation=REMOVE`: `value` (`java.lang.Boolean`)
    
-   With `operation=RETAIN_ALL`: `value` (`java.lang.Boolean`)
    
-   With `operation=SIZE`: `value` (`java.lang.Integer`)
    
-   With `operation=ITERATOR`: `iterator`
    
-   With `operation=ARRAY`: `list`
    
-   With `operation=CLEAR`: `unchanged`
    

Not known when `propagateIncomingBodyIfNoReturnValue` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The component needs an Ignite node: [Ignite](ignite-summary.md) describes the ways to give it one. A node of its own with the default configuration takes one line in `application.properties`. On Java 17 and later, Ignite also needs the `--add-opens` JVM options that its documentation lists.

```properties
camel.component.ignite-set.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

`ADD` adds the body to the set, and sets the body to `true` when the item was not in the set yet. `SIZE` then sets the number of items as the body:

```yaml
- route:
    from:
      uri: direct:visit
      steps:
        - to:
            uri: ignite-set:visitedPages
            parameters:
              operation: ADD
        - to:
            uri: ignite-set:visitedPages
            parameters:
              operation: SIZE
        - log:
            message: "Pages visited: ${body}"
```