# InfluxDB

**Since Camel 2.18**

**Only producer is supported**

This component allows you to interact with [InfluxDB](https://influxdata.com/time-series-platform/influxdb/) v1, a time series database.

The native body type for this component is `Point` (the native influxdb class). However, it can also accept `Map<String, Object>` as message body, and it will get converted to `Point.class`, please note that the map must contain an element with `camelInfluxDB.MeasurementName` as key. The other entries of the map are the fields of the point; the map itself is not changed, so it can be immutable.

Additionally, you may register your own Converters to your data type to `Point`, or use the (un)marshalling tools provided by Camel.

> **Note**
> For InfluxDB v2 check the [InfluxDB2 component](influxdb2-component.md).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-influxdb</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

influxdb://beanName?\[options\]

The producer allows sending messages to an InfluxDB configured in the registry, using the native java driver.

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

The InfluxDB component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **influxDB** (producer) | **Autowired** The org.influxdb.InfluxDB client that all endpoints of the component use. When it is set or autowired, the endpoints do not look up the bean named in their URI path. |  | InfluxDB |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The InfluxDB endpoint is configured using URI syntax:

influxdb:connectionBean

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

## Operations

The `operation` option selects what the producer does with each message: `insert` (the default) writes the body, `query` runs the query of the `camelInfluxDB.query` header or of the `query` option and gives its `QueryResult`, and `ping` gives the `Pong` of the server. The value is not case-sensitive, and an endpoint with another operation fails to start.

InfluxDB answers a query it cannot run, such as a query on a database that does not exist, with the error in the result instead of an error status, so the client returns that result. An error in the result of the query, or of one of its statements, fails the exchange with a `CamelInfluxDbException` whose message holds the error of the server.

## Example

Below is an example route that stores a point into the db (taking the db name from the URI) specific key:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
        .to("influxdb://connectionBean?databaseName=myTimeSeriesDB");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="influxdb://connectionBean?databaseName=myTimeSeriesDB"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: influxdb://connectionBean
            parameters:
              databaseName: myTimeSeriesDB
```