# Drill

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run SQL on files and on other databases with [Apache Drill](https://drill.apache.org/): on JSON, CSV and Parquet files, on folders full of them, and in the cloud. The files need no table.

-   **Category**: Database, Big Data
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/drill.md), [Quarkus](../../camel-quarkus/next/reference/extensions/drill.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-drill</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-drill-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-drill</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-drill` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

This reads a file that comes with Drill:

**Java**

```java
from("timer:report?repeatCount=1")
    .setHeader("CamelDrillQuery",
        constant("SELECT full_name, position_title FROM cp.`employee.json` LIMIT 2"))
    .to("drill:localhost?mode=DRILLBIT&port=31010")
    .split(simple("${body}"))
        .log("${body[full_name]} is ${body[position_title]}")
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:report?repeatCount=1"/>
  <setHeader name="CamelDrillQuery">
    <constant>SELECT full_name, position_title FROM cp.`employee.json` LIMIT 2</constant>
  </setHeader>
  <to uri="drill:localhost?mode=DRILLBIT&amp;port=31010"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[full_name]} is ${body[position_title]}"/>
  </split>
</route>
```

**YAML**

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
                expression: "SELECT full_name, position_title FROM cp.`employee.json` LIMIT 2"
        - to:
            uri: drill:localhost
            parameters:
              mode: DRILLBIT
              port: 31010
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[full_name]} is ${body[position_title]}"
```

```bash
docker run -dit -p 31010:31010 apache/drill:1.21.2
```

It writes `Sheri Nowmer is President` and a second line.

-   The SQL is in the header `CamelDrillQuery`, and not in the body
    
-   The body after it is a list, with a `Map` for each row. All rows are in the memory, so use `LIMIT`
    
-   Your own files are in the schema `dfs`, such as `` dfs.`/data/orders.json` ``. The path is one on the Drill server
    
-   Drill must run when the route starts. Otherwise, the route does not start
    

## Where It Runs

 
| You use | What you need |
| --- | --- |
| The Camel CLI | It does not work with `camel run`, which ends with `IllegalAccessError`. Use `camel export`, and start the application with Maven |
| Java 21 | Nothing |
| A newer Java, such as 27 | Start Java with `-Dio.netty.noUnsafe=false`. Without it, the route ends with `PooledDirectByteBuf cannot be cast` |

The reason is the driver of Drill, which changes the inside of the network library Netty.

## One Server or a Cluster

  
| mode | port | Who answers |
| --- | --- | --- |
| `DRILLBIT` | `31010` | The server in the address |
| `ZK` (default) | `2181` | The address is the one of ZooKeeper, which knows all the servers. When yours do not use the default names, set `directory` and `clusterId` too |
> **Caution**
> Put no text from outside into the SQL. The component has no parameters for values. Whoever can set the header `CamelDrillQuery` can run any SQL.

## URI format

```
drill:host[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Drill endpoint is configured using URI syntax:

```
drill:host
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.drill.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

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