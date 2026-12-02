# Ignite Compute

**Since Camel 2.17**

**Only producer is supported**

The Ignite Compute endpoint is one of camel-ignite endpoints which allows you to run [compute operations](https://apacheignite.readme.io/docs/compute-grid) on the cluster by passing in an IgniteCallable, an IgniteRunnable, an IgniteClosure, or collections of them, along with their parameters if necessary.

The host part of the endpoint URI is a symbolic endpoint ID, it is not used for any purposes.

The endpoint tries to run the object passed in the body of the IN message as the compute job. It expects different payload types depending on the execution type.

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

The Ignite Compute component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Ignite Compute endpoint is configured using URI syntax:

ignite-compute:endpointId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpointId** (producer) | **Required** An identifier of the endpoint, not used by the component: it only tells endpoints apart. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterGroupExpression** (producer) | A ClusterGroupExpression that returns the ClusterGroup whose nodes run the jobs (Ignite.compute(ClusterGroup)), such as one of ClusterGroupExpressions. By default the jobs run on the server nodes of the cluster. |  | ClusterGroupExpression |
| **computeName** (producer) | The task name that Ignite gives the jobs (IgniteCompute.withName), as in its task events. |  | String |
| **executionType** (producer) | 
**Required** The compute operation, which decides what the body must be: CALL runs an IgniteCallable or a Collection of them, RUN an IgniteRunnable or a Collection of them, BROADCAST an IgniteCallable, IgniteRunnable or IgniteClosure on each node, APPLY an IgniteClosure with the CamelIgniteComputeParameters header, EXECUTE a ComputeTask or its Class (or the task of taskName), and AFFINITY\_CALL and AFFINITY\_RUN an IgniteCallable or IgniteRunnable on the node of an affinity key. The CamelIgniteComputeExecutionType header overrides it.

Enum values:

-   CALL
    
-   BROADCAST
    
-   APPLY
    
-   EXECUTE
    
-   RUN
    
-   AFFINITY\_CALL
    
-   AFFINITY\_RUN
    





 |  | IgniteComputeExecutionType |
| **propagateIncomingBodyIfNoReturnValue** (producer) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **taskName** (producer) | The name of a ComputeTask deployed in the cluster that EXECUTE runs (IgniteCompute.execute(String, Object)) when the body is not a ComputeTask or its Class. The body is the argument of the task, or the CamelIgniteComputeParameters header when there is no body. |  | String |
| **timeoutMillis** (producer) | The timeout in milliseconds of the task (IgniteCompute.withTimeout): the task fails when it runs longer. 0 or unset means no timeout. |  | Long |
| **treatCollectionsAsCacheObjects** (producer) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Ignite Compute component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteComputeExecutionType** (producer) Constant: [`IGNITE_COMPUTE_EXECUTION_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_COMPUTE_EXECUTION_TYPE) | 
The compute operation to perform, overriding the executionType option.

Enum values:

-   CALL
    
-   BROADCAST
    
-   APPLY
    
-   EXECUTE
    
-   RUN
    
-   AFFINITY\_CALL
    
-   AFFINITY\_RUN
    





 |  | IgniteComputeExecutionType |
| **CamelIgniteComputeParameters** (producer) Constant: [`IGNITE_COMPUTE_PARAMS`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_COMPUTE_PARAMS) | The argument of the job. APPLY passes it to the IgniteClosure, once per element when it is a Collection; BROADCAST of an IgniteClosure passes it to the closure on each node; EXECUTE passes it to the ComputeTask (with the taskName option, only when there is no body). |  | Collection |
| **CamelIgniteComputeReducer** (producer) Constant: [`IGNITE_COMPUTE_REDUCER`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_COMPUTE_REDUCER) | An IgniteReducer that reduces the results of the jobs to one result: used by CALL of a Collection of IgniteCallables, and by APPLY with a Collection of parameters. |  | IgniteReducer |
| **CamelIgniteComputeAffinityCacheName** (producer) Constant: [`IGNITE_COMPUTE_AFFINITY_CACHE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_COMPUTE_AFFINITY_CACHE_NAME) | The name of the cache of the affinity key, required by AFFINITY\_CALL and AFFINITY\_RUN. |  | String |
| **CamelIgniteComputeAffinityKey** (producer) Constant: [`IGNITE_COMPUTE_AFFINITY_KEY`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_COMPUTE_AFFINITY_KEY) | The affinity key, required by AFFINITY\_CALL and AFFINITY\_RUN: the job runs on the node that holds the data of this key in the affinity cache. |  | Object |

## Message Body

The message body at each side of the Ignite Compute component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `list` | The job to run on the cluster, by executionType: an IgniteCallable for CALL and AFFINITY\_CALL, an IgniteRunnable for RUN and AFFINITY\_RUN, a Collection of them for CALL and RUN, an IgniteCallable, IgniteRunnable or IgniteClosure for BROADCAST, an IgniteClosure for APPLY, and a ComputeTask or its Class for EXECUTE. Its parameters are in the CamelIgniteComputeParameters header. With taskName, EXECUTE runs that task with the body as its argument, or with that header when there is no body. Otherwise text or no body fails.
Not known when `taskName` is set.

 |
| **Producer output** | `unknown` | The result of the job. A Collection of callables, a broadcast and an APPLY of a Collection of parameters give a Collection of the results, unless an IgniteReducer in the CamelIgniteComputeReducer header reduces them. RUN and AFFINITY\_RUN have no result and keep the body, or leave no body with propagateIncomingBodyIfNoReturnValue=false. A broadcast IgniteRunnable leaves no body.

-   With `executionType=RUN`: `unchanged`
    
-   With `executionType=AFFINITY_RUN`: `unchanged`
    
-   With `executionType=BROADCAST`: `list` or `null`
    

Not known when `propagateIncomingBodyIfNoReturnValue` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Expected payload types

Each operation expects the indicated types:

 
| Operation | Expected payloads |
| --- | --- |
| CALL | Collection of IgniteCallable, or a single IgniteCallable. |
| BROADCAST | IgniteCallable, IgniteRunnable, IgniteClosure. |
| APPLY | IgniteClosure. |
| EXECUTE | ComputeTask, Class<? extends ComputeTask> or an object representing parameters if the taskName option is not null. |
| RUN | A Collection of IgniteRunnables, or a single IgniteRunnable. |
| AFFINITY\_CALL | IgniteCallable. |
| AFFINITY\_RUN | IgniteRunnable. |

Without a body the producer fails, except EXECUTE with the `taskName` option, which then passes the `CamelIgniteComputeParameters` header to the task. RUN and AFFINITY\_RUN have no result: they keep the body, or leave no body when `propagateIncomingBodyIfNoReturnValue` is `false`.

## Usage

The component needs an Ignite node: [Ignite](ignite-summary.md) describes the ways to give it one. A node of its own with the default configuration takes one line in `application.properties`. On Java 17 and later, Ignite also needs the `--add-opens` JVM options that its documentation lists.

```properties
camel.component.ignite-compute.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

The body is the job to run. Here it is an `IgniteCallable` bean named `wordCountJob`, and the result of the job becomes the body:

```yaml
- route:
    from:
      uri: direct:compute
      steps:
        - setBody:
            expression:
              simple:
                expression: "${ref:wordCountJob}"
        - to:
            uri: ignite-compute:compute
            parameters:
              executionType: CALL
        - log:
            message: "Result: ${body}"
```