# InfluxDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write measured values with their time, such as temperatures or the load of a server, to [InfluxDB](https://www.influxdata.com/) 1.

For InfluxDB 2, use [InfluxDB2](influxdb2-component.md).

-   **Category**: Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/influxdb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/influxdb.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-influxdb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-influxdb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-influxdb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-influxdb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Store the temperature of the kitchen every ten seconds:

**Java**

```java
from("timer:measure?period=10000")
    .setBody().groovy("""
        ['camelInfluxDB.MeasurementName': 'kitchen',
         temperature: 20 + Math.random() * 5d]""")
    .to("influxdb:influx?databaseName=sensors"
        + "&checkDatabaseExistence=true&autoCreateDatabase=true");
```

**XML**

```xml
<route>
  <from uri="timer:measure?period=10000"/>
  <setBody>
    <groovy>
      ['camelInfluxDB.MeasurementName': 'kitchen',
       temperature: 20 + Math.random() * 5d]
    </groovy>
  </setBody>
  <to uri="influxdb:influx?databaseName=sensors&amp;
           checkDatabaseExistence=true&amp;autoCreateDatabase=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:measure
      parameters:
        period: 10000
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  ['camelInfluxDB.MeasurementName': 'kitchen',
                   temperature: 20 + Math.random() * 5d]
        - to:
            uri: influxdb:influx
            parameters:
              databaseName: sensors
              checkDatabaseExistence: true
              autoCreateDatabase: true
```

`influx` is the client, which knows the address and the login:

```properties
camel.beans.influx = #class:org.influxdb.InfluxDBFactory#connect('http://localhost:8086', 'admin', '{{env:INFLUX_PASSWORD}}')
```

-   `camelInfluxDB.MeasurementName` is the name of the measurement. All other entries are values
    
-   The time is the one of the server, when it gets the value
    
-   The last two options make the database `sensors` at the start when it does not exist. Without them, each message fails then
    

## Operations

  
| operation | What it does | The body after it |
| --- | --- | --- |
| `insert` (default) | Writes the value in the body: a `Map` as above, or a `Point` of the Java client, which can have tags and a time | Stays |
| `query` | Runs the query in the option `query`, or in the header `camelInfluxDB.query` | A `QueryResult` |
| `ping` | Looks if the server answers | A `Pong` |

For many values in one request, set `batch=true`. The body is then a `BatchPoints` of the Java client.

This writes the average of the last hour:

**Java**

```java
from("timer:report?period=60000")
    .to("influxdb:influx?databaseName=sensors&operation=query"
        + "&query=SELECT mean(temperature) FROM kitchen WHERE time > now() - 1h")
    .log("${body.results[0].series[0].values[0][1]} degrees");
```

**XML**

```xml
<route>
  <from uri="timer:report?period=60000"/>
  <to uri="influxdb:influx?databaseName=sensors&amp;operation=query&amp;
           query=SELECT mean(temperature) FROM kitchen WHERE time > now() - 1h"/>
  <log message="${body.results[0].series[0].values[0][1]} degrees"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:report
      parameters:
        period: 60000
      steps:
        - to:
            uri: influxdb:influx
            parameters:
              databaseName: sensors
              operation: query
              query: SELECT mean(temperature) FROM kitchen WHERE time > now() - 1h
        - log:
            message: "${body.results[0].series[0].values[0][1]} degrees"
```

When InfluxDB cannot run the query, such as for a database that does not exist, the route fails with a `CamelInfluxDbException`.

## URI format

```
influxdb:connectionBean[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The InfluxDB endpoint is configured using URI syntax:

```
influxdb:connectionBean
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionBean** (producer) | **Required** The name of the org.influxdb.InfluxDB client bean in the registry that the endpoint uses. The bean is not looked up when the influxDB component option is set or autowired: that client is used instead. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateDatabase** (producer) | Whether to create the database of the databaseName option when the endpoint starts and the database does not exist. It is used only when checkDatabaseExistence is true. | false | boolean |
| **batch** (producer) | Whether the insert operation writes an org.influxdb.dto.BatchPoints body in one request, instead of a single org.influxdb.dto.Point. The database and the retention policy of the BatchPoints are used, not the databaseName and retentionPolicy options or their headers. | false | boolean |
| **checkDatabaseExistence** (producer) | Whether to run SHOW DATABASES when the endpoint starts, to check that the database of the databaseName option exists. A missing database fails the start of the endpoint, unless autoCreateDatabase is true: then the database is created. The databaseName option must be set. | false | boolean |
| **databaseName** (producer) | The name of the database that the producer writes points to and runs queries on. The camelInfluxDB.databaseName header replaces this option. If neither is set, the database set on the InfluxDB client is used. A BatchPoints body carries its own database. |  | String |
| **operation** (producer) | 
The operation that the producer performs: insert writes the body to InfluxDB, query runs the query and gives its QueryResult as the body, and ping gives the Pong of the server as the body. The value is not case-sensitive, and another value fails the start of the endpoint.

Enum values:

-   insert
    
-   query
    
-   ping
    





 | insert | String |
| **query** (producer) | The InfluxQL query that the query operation runs. The camelInfluxDB.query header replaces this option, and the query operation fails if neither is set. |  | String |
| **retentionPolicy** (producer) | The name of the retention policy that the producer writes a single point to. If not set, the point is written without a retention policy, so InfluxDB uses the default retention policy of the database (autogen on a database that InfluxDB 1.0 or later created). If neither this option nor databaseName (or their headers) is set, the database and the retention policy set on the InfluxDB client are used. The camelInfluxDB.RetentionPolicy header replaces this option. A BatchPoints body carries its own retention policy. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.influxdb.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **influxDB** (producer) | **Autowired** The org.influxdb.InfluxDB client that all endpoints of the component use. When it is set or autowired, the endpoints do not look up the bean named in their URI path. |  | InfluxDB |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The InfluxDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **camelInfluxDB.RetentionPolicy** (producer) Constant: [`RETENTION_POLICY_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-influxdb/latest/org/apache/camel/component/influxdb/InfluxDbConstants.html#RETENTION_POLICY_HEADER) | The name of the retention policy to write a single point to. It replaces the retentionPolicy option; an empty value is ignored. It is not used for a BatchPoints body. |  | String |
| **camelInfluxDB.databaseName** (producer) Constant: [`DBNAME_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-influxdb/latest/org/apache/camel/component/influxdb/InfluxDbConstants.html#DBNAME_HEADER) | The name of the database to write a single point to or to run the query on. It replaces the databaseName option; an empty value is ignored. It is not used for a BatchPoints body. |  | String |
| **camelInfluxDB.query** (producer) Constant: [`INFLUXDB_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-influxdb/latest/org/apache/camel/component/influxdb/InfluxDbConstants.html#INFLUXDB_QUERY) | The InfluxQL query that the query operation runs. It replaces the query option; an empty value is ignored. |  | String |

## Message Body

The message body at each side of the InfluxDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `map` | 
The org.influxdb.dto.Point to write, or a Map of the field names and their values with the measurement name under the camelInfluxDB.MeasurementName key. Text, bytes or a List of Points fail: line protocol is not parsed. With batch=true the body must be a BatchPoints. The query and ping operations do not read the body: the query comes from the camelInfluxDB.query header or the query option.

-   With `batch=true`: `pojo` (`org.influxdb.dto.BatchPoints`)
    
-   With `operation=query`: `any`
    
-   With `operation=ping`: `any`
    





 |
| **Producer output** | `unchanged` | 

An insert leaves the body unchanged. A query gives the QueryResult of InfluxDB; an error the server reports in it (such as an unknown database) fails the exchange instead. Ping gives the Pong with the version of the server.

-   With `operation=query`: `pojo` (`org.influxdb.dto.QueryResult`)
    
-   With `operation=ping`: `pojo` (`org.influxdb.dto.Pong`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).