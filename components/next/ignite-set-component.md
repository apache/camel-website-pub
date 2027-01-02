# Ignite Sets

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A set that all copies of your application share, in the memory of [Ignite](https://ignite.apache.org/docs/ignite2/latest/data-structures/queue-and-set). Each element is in it only once.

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

Greet each visitor only the first time, no matter which copy of the application they come to:

**Java**

```java
from("platform-http:/hello/{name}")
    .setBody(simple("${header.name}"))
    .to("ignite-set:visitors?operation=ADD")
    .choice()
        .when(simple("${body} == true"))
            .setBody(simple("Welcome, ${header.name}"))
        .otherwise()
            .setBody(simple("Welcome back, ${header.name}"))
    .end();
```

**XML**

```xml
<route>
  <from uri="platform-http:/hello/{name}"/>
  <setBody>
    <simple>${header.name}</simple>
  </setBody>
  <to uri="ignite-set:visitors?operation=ADD"/>
  <choice>
    <when>
      <simple>${body} == true</simple>
      <setBody>
        <simple>Welcome, ${header.name}</simple>
      </setBody>
    </when>
    <otherwise>
      <setBody>
        <simple>Welcome back, ${header.name}</simple>
      </setBody>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/hello/{name}
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.name}"
        - to:
            uri: ignite-set:visitors
            parameters:
              operation: ADD
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} == true"
                steps:
                  - setBody:
                      expression:
                        simple:
                          expression: "Welcome, ${header.name}"
            otherwise:
              steps:
                - setBody:
                    expression:
                      simple:
                        expression: "Welcome back, ${header.name}"
```

```properties
camel.component.ignite-set.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

This starts an Ignite node inside your application. Java needs some options for it, see [Start Ignite](ignite-summary.md#_start_ignite). To use several Ignite components, [share one node](ignite-summary.md#_one_node_for_several_components).

`ADD` gives `true` when the element is new, and `false` when it was there already.

## Operations

 
| operation | What it does |
| --- | --- |
| `ADD` | Adds the body |
| `CONTAINS` | Looks if the body is there |
| `REMOVE` | Removes the body |
| `SIZE` | Counts the elements |
| `RETAIN_ALL` | Removes everything that is not in the body |
| `CLEAR` | Removes everything |
| `ARRAY`, `ITERATOR` | Gives all elements |

The header `CamelIgniteSetsOperation` can choose the operation for each message. Without it and without the option, the route fails. `ADD`, `CONTAINS`, `REMOVE` and `RETAIN_ALL` fail without a body.

## URI format

```
ignite-set:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite Sets endpoint is configured using URI syntax:

```
ignite-set:name
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-set.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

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