# Ignite ID Generator

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Count up over all copies of your application with [Ignite](https://ignite.apache.org/docs/ignite2/latest/data-structures/id-generator), so that no number comes twice.

-   **Category**: Cache, Clustering
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ignite.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ignite.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ignite</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ignite-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ignite</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ignite` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Each order gets a number, and the first one is 1001:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST")
    .to("ignite-idgen:orderIds?operation=INCREMENT_AND_GET"
        + "&initialValue=1000")
    .setBody(simple("Your order has the number ${body}"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
  <to uri="ignite-idgen:orderIds?operation=INCREMENT_AND_GET&amp;
           initialValue=1000"/>
  <setBody>
    <simple>Your order has the number ${body}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - to:
            uri: ignite-idgen:orderIds
            parameters:
              operation: INCREMENT_AND_GET
              initialValue: 1000
        - setBody:
            expression:
              simple:
                expression: "Your order has the number ${body}"
```

```properties
camel.component.ignite-idgen.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

This starts an Ignite node inside your application. Java needs some options for it, see [Start Ignite](ignite-summary.md#_start_ignite). To use several Ignite components, [share one node](ignite-summary.md#_one_node_for_several_components).

> **Caution**
> The numbers are not without gaps, and a later number can be lower. Each node takes 1,000 numbers at once, as this is faster. With `batchSize=1`, a node asks for each number. When all nodes have stopped, the sequence begins again, unless Ignite stores its data on disk.

## Operations

 
| operation | What you get |
| --- | --- |
| `INCREMENT_AND_GET` | The next number |
| `GET_AND_INCREMENT` | The number now, and then it goes one up |
| `ADD_AND_GET`, `GET_AND_ADD` | The same, but it goes up by the number in the body |
| `GET` | The number now |

The header `CamelIgniteIdGenOperation` can choose the operation for each message. Without it and without the option, the route fails.

## URI format

```
ignite-idgen:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite ID Generator endpoint is configured using URI syntax:

```
ignite-idgen:name
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-idgen.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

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