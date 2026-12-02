# Ignite ID Generator

**Since Camel 2.17**

**Only producer is supported**

The Ignite ID Generator endpoint is one of camel-ignite endpoints that allow you to interact with [Ignite Atomic Sequences and ID Generators](https://apacheignite.readme.io/docs/id-generator).

`ADD_AND_GET` and `GET_AND_ADD` add the number in the body to the sequence, and fail without a body. The other operations do not use the body. The operation is the `operation` option, or the `CamelIgniteIdGenOperation` header; without either, the producer fails.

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

The Ignite ID Generator component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Ignite ID Generator endpoint is configured using URI syntax:

ignite-idgen:name

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the IgniteAtomicSequence. It is created with initialValue when it does not exist. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **batchSize** (producer) | The number of sequence values that this node reserves at once (IgniteAtomicSequence.batchSize). By default the atomicSequenceReserveSize of the AtomicConfiguration of Ignite, 1000. Must be above 0. |  | Integer |
| **initialValue** (producer) | The value of the sequence when this endpoint creates it. Ignored when the sequence exists. | 0 | Long |
| **operation** (producer) | 
The operation on the sequence, which returns its value as a Long: GET, INCREMENT\_AND\_GET, GET\_AND\_INCREMENT, and ADD\_AND\_GET and GET\_AND\_ADD, which add the number in the body. The CamelIgniteIdGenOperation header overrides it; with neither, the producer fails.

Enum values:

-   ADD\_AND\_GET
    
-   GET
    
-   GET\_AND\_ADD
    
-   GET\_AND\_INCREMENT
    
-   INCREMENT\_AND\_GET
    





 |  | IgniteIdGenOperation |
| **propagateIncomingBodyIfNoReturnValue** (producer) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **treatCollectionsAsCacheObjects** (producer) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Ignite ID Generator component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteIdGenOperation** (producer) Constant: [`IGNITE_IDGEN_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_IDGEN_OPERATION) | 
The ID generator operation to invoke, overriding the operation option.

Enum values:

-   ADD\_AND\_GET
    
-   GET
    
-   GET\_AND\_ADD
    
-   GET\_AND\_INCREMENT
    
-   INCREMENT\_AND\_GET
    





 |  | IgniteIdGenOperation |

## Message Body

The message body at each side of the Ignite ID Generator component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
ADD\_AND\_GET and GET\_AND\_ADD add the body to the sequence: a number, or text of one; no body fails. The other operations do not use the body. The operation is the operation option or the CamelIgniteIdGenOperation header; with neither the producer fails.

-   With `operation=ADD_AND_GET`: `value` or `text`
    
-   With `operation=GET_AND_ADD`: `value` or `text`
    





 |
| **Producer output** | `value` (`java.lang.Long`) | The value of the sequence, as a Long. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The component needs an Ignite node: [Ignite](ignite-summary.md) describes the ways to give it one. A node of its own with the default configuration takes one line in `application.properties`. On Java 17 and later, Ignite also needs the `--add-opens` JVM options that its documentation lists.

```properties
camel.component.ignite-idgen.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

Each `INCREMENT_AND_GET` returns the next number of the `orderIds` sequence, which starts after its `initialValue`:

```yaml
- route:
    from:
      uri: direct:nextOrderId
      steps:
        - to:
            uri: ignite-idgen:orderIds
            parameters:
              operation: INCREMENT_AND_GET
              initialValue: 1000
        - log:
            message: "Order id: ${body}"
```