# Drill

**Since Camel 2.19**

**Only producer is supported**

The Drill component gives you the ability to query the [Apache Drill Cluster](https://drill.apache.org/).

Drill is an Apache open-source SQL query engine for Big Data exploration. Drill is designed from the ground up to support high-performance analysis on the semi-structured and rapidly evolving data coming from modern Big Data applications, while still providing the familiarity and ecosystem of ANSI SQL, the industry-standard query language

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-drill</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

drill://host\[?options\]

## Options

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

The Drill component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Drill endpoint is configured using URI syntax:

drill:host

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The host name or IP address of the ZooKeeper server of the Drill cluster in ZK mode, or of the Drillbit in DRILLBIT mode. In ZK mode, local (JDBC URL jdbc:drill:zk=local) makes the Drill JDBC driver start an embedded Drillbit, which needs the Drill server libraries on the classpath; port, directory and clusterId are then not used. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterId** (producer) | The cluster id of the Drillbits in ZooKeeper (drill.exec.cluster-id in Drill, drillbits1 by default), which goes in the JDBC URL after directory. When only directory is set, clusterId is drillbits1. When neither is set, the Drill JDBC driver uses its own configuration. Only used in ZK mode. |  | String |
| **directory** (producer) | The root directory of Drill in ZooKeeper (drill.exec.zk.root in Drill, drill by default), which goes in the JDBC URL as zk=host:port/directory/clusterId. When only clusterId is set, directory is drill. When neither is set, the Drill JDBC driver uses its own configuration. Only used in ZK mode. |  | String |
| **mode** (producer) | 
How the Drill JDBC driver reaches the cluster. ZK looks up the Drillbits registered in ZooKeeper at host and port (JDBC URL jdbc:drill:zk=host:port/directory/clusterId). DRILLBIT connects directly to the Drillbit at host and port (jdbc:drill:drillbit=host:port), and ignores directory and clusterId.

Enum values:

-   ZK
    
-   DRILLBIT
    





 | ZK | DrillConnectionMode |
| **port** (producer) | The port of the ZooKeeper server in ZK mode, or of the Drillbit in DRILLBIT mode. The default 2181 is the ZooKeeper client port: in DRILLBIT mode set the user port of the Drillbit instead, 31010 by default in Drill. | 2181 | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Drill component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDrillQuery** (producer) Constant: [`DRILL_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-drill/latest/org/apache/camel/component/drill/DrillConstants.html#DRILL_QUERY) | The SQL query to run on Drill. The producer takes the query only from this header, not from the message body. |  | String |

## Message Body

The message body at each side of the Drill component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not read: the query comes from the CamelDrillQuery header, and a query in the body without that header fails. |
| **Producer output** | `list` (`java.util.List<java.util.Map<String, Object>>`) | The rows of the query: a List of Maps of the column names (case insensitive) and their values, an empty List for no rows. A statement such as CREATE TABLE AS, DROP or ALTER SESSION gives the one row Drill answers with, such as ok and summary. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Drill Producer

The producer executes a query using the **CamelDrillQuery** header and puts the results into the body.

For example, the following route queries the sample data that comes with Drill, through a Drillbit on the local machine:

```yaml
- route:
    from:
      uri: timer:report
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelDrillQuery
            expression:
              constant:
                expression: "SELECT full_name, position_title FROM cp.`employee.json` LIMIT 5"
        - to:
            uri: drill:localhost
            parameters:
              mode: DRILLBIT
              port: 31010
        - log:
            message: "${body}"
```