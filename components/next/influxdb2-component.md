# InfluxDB2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This component allows you to interact with [InfluxDB](https://influxdata.com/time-series-platform/influxdb/) 2.x, a time series database. The native body type for this component is `Point` (the native InfluxDB class). However, it can also accept `Map<String, Object>` as message body, and it will get converted to `Point.class`, please note that the map must contain an element with `CamelInfluxDB2MeasurementName` as key. The other entries of the map are the fields of the point; the map itself is not changed, so it can be immutable.

Additionally, you may register your own Converters to your data type to `Point`, or use the (un)marshalling tools provided by Camel.

-   **Category**: Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.20
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/influxdb2.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-influxdb2</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-influxdb2-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-influxdb2` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
influxdb2://connectionBean?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

The producer allows sending messages to an InfluxDB configured in the registry, using the native java driver.

## Example

Below is an example route that stores a point into the db (taking the db name from the URI) specific key:

**Java**

```java
from("direct:start")
        .to("influxdb2://connectionBean?org=myOrg&bucket=myBucket");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="influxdb2://connectionBean?org=myOrg&amp;bucket=myBucket"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: influxdb2://connectionBean
            parameters:
              org: myOrg
              bucket: myBucket
```

## Writes are synchronous

The producer writes with the synchronous write API of the InfluxDB client (`WriteApiBlocking`): the exchange continues when InfluxDB has answered the write request. A write that InfluxDB rejects (for example, a line it cannot parse, an unknown bucket or a token that is not authorized), or a request that cannot be sent, fails the exchange with a `CamelInfluxDb2Exception` whose cause is the `InfluxException` of the client, so the error handler of the route can redeliver it or move it to a dead letter channel.

Each exchange is one write request. To write many points with one request, send a `Points`, `Measurements` or `Records` body, for example, from an [Aggregate](eips/aggregate-eip.md) EIP.

InfluxDB needs at least one field in a point, and the client skips a point without a field that has a value (no field at all, or only fields whose value is `null`, NaN or infinite) instead of writing it. Such a `Point`, also one converted from a `Map` or one of the points of a `Points` body, fails the exchange with a `CamelInfluxDb2Exception`, and nothing is written.

## Organization and bucket at startup

When `autoCreateOrg` is `true` (the default), the endpoint looks the organization up when it starts and creates it when it does not exist. When `autoCreateBucket` is `true` (the default), it does the same for the bucket, in the organization of the endpoint. With `autoCreateOrg=false`, a missing bucket is created only when that organization exists, and otherwise the endpoint fails to start.

A write names the organization and the bucket, so the endpoint does not need them to be looked up: with `autoCreateOrg=false` and `autoCreateBucket=false` it does not call InfluxDB when it starts, and the route starts while InfluxDB is down. An organization or a bucket that does not exist then fails the write, and so the exchange.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The InfluxDB2 endpoint is configured using URI syntax:

```
influxdb2:connectionBean
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionBean** (producer) | **Required** The name of the com.influxdb.client.InfluxDBClient bean to look up in the registry. It is not looked up when the component has a client, set with its influxDBClient option or autowired. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateBucket** (producer) | Whether the endpoint looks up the bucket of the bucket option when it starts, and creates it in the organization of the org option when it does not exist. If autoCreateOrg is false and that organization does not exist, the endpoint fails to start. A bucket that the CamelInfluxDB2Bucket header names is not created. Not used by the PING operation. | true | boolean |
| **autoCreateOrg** (producer) | Whether the endpoint looks up the organization of the org option when it starts, and creates it when it does not exist. An organization that the CamelInfluxDB2Org header names is not created. Not used by the PING operation. | true | boolean |
| **bucket** (producer) | The name of the bucket to write to. The CamelInfluxDB2Bucket header replaces this option for a write, so the option can be left out when autoCreateBucket is false. The autoCreateBucket option uses this bucket when the endpoint starts, and the endpoint fails to start without it. Not used by the PING operation. |  | String |
| **operation** (producer) | 
The operation of the producer. INSERT writes the body to the bucket. PING calls the ping endpoint of InfluxDB and sets the body to a Boolean: true when InfluxDB answered with success, false otherwise.

Enum values:

-   INSERT
    
-   PING
    





 | INSERT | Operation |
| **org** (producer) | The name of the organization to write to. The CamelInfluxDB2Org header replaces this option for a write, so the option can be left out when autoCreateOrg and autoCreateBucket are false. The autoCreateOrg and autoCreateBucket options use this organization when the endpoint starts: with autoCreateOrg, or with autoCreateBucket and a bucket that does not exist yet, the endpoint fails to start without it. Not used by the PING operation. |  | String |
| **retentionPolicy** (producer) | **Deprecated** The name of a retention policy, which InfluxDB 1.x has and InfluxDB 2.x does not. Deprecation note: Never read by the component: the InfluxDB 2.x write API has no retention policy, retention is a property of the bucket. | default | String |
| **writePrecision** (producer) | 

The precision of the timestamps in a Measurement, Record, Measurements or Records body. It does not apply to a Point, a Map or a Points body, as the client writes each Point with its own precision (ns unless set with Point.time). The CamelInfluxDB2WritePrecision header replaces this option.

Enum values:

-   ms
    
-   s
    
-   us
    
-   ns
    





 | ms | WritePrecision |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.influxdb2.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **influxDBClient** (producer) | **Autowired** The com.influxdb.client.InfluxDBClient that all endpoints use. When it is set or autowired, the connectionBean of an endpoint is not looked up in the registry. The component does not close this client. |  | InfluxDBClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The InfluxDB2 component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelInfluxDB2MeasurementName** (producer) Constant: [`MEASUREMENT`](https://javadoc.io/doc/org.apache.camel/camel-influxdb2/latest/org/apache/camel/component/influxdb2/InfluxDb2Constants.html#MEASUREMENT) | The key of the measurement name in a Map body, which the producer converts to a Point whose fields are the other entries of the Map. The producer does not read a message header of this name. |  | String |
| **camelInfluxDB.RetentionPolicy** (producer) Constant: [`RETENTION_POLICY`](https://javadoc.io/doc/org.apache.camel/camel-influxdb2/latest/org/apache/camel/component/influxdb2/InfluxDb2Constants.html#RETENTION_POLICY) | **Deprecated** The name of a retention policy, which InfluxDB 1.x has and InfluxDB 2.x does not. Deprecation note: Never read by the component: the InfluxDB 2.x write API has no retention policy, retention is a property of the bucket. |  | String |
| **CamelInfluxDB2Org** (producer) Constant: [`ORG`](https://javadoc.io/doc/org.apache.camel/camel-influxdb2/latest/org/apache/camel/component/influxdb2/InfluxDb2Constants.html#ORG) | The name of the organization to write to, overriding the org option on the endpoint. |  | String |
| **CamelInfluxDB2Bucket** (producer) Constant: [`BUCKET`](https://javadoc.io/doc/org.apache.camel/camel-influxdb2/latest/org/apache/camel/component/influxdb2/InfluxDb2Constants.html#BUCKET) | The name of the bucket to write to, overriding the bucket option on the endpoint. |  | String |
| **CamelInfluxDB2WritePrecision** (producer) Constant: [`WRITE_PRECISION`](https://javadoc.io/doc/org.apache.camel/camel-influxdb2/latest/org/apache/camel/component/influxdb2/InfluxDb2Constants.html#WRITE_PRECISION) | 
The precision of the timestamps in a Measurement, Record, Measurements or Records body, which replaces the writePrecision option. It does not apply to a Point, a Map or a Points body.

Enum values:

-   ms
    
-   s
    
-   us
    
-   ns
    





 |  | WritePrecision |

## Message Body

The message body at each side of the InfluxDB2 component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` or `map` | 
A com.influxdb.client.write.Point, or the Measurement, Record, Points, Measurements or Records wrappers of the component (package org.apache.camel.component.influxdb2.data), or a Map of the field names and their values with the measurement name under the CamelInfluxDB2MeasurementName key. Text, a List or an annotated class that is not wrapped fail: wrap a line protocol String in a Record and an annotated object in a Measurement. A Point without a field that has a value (also from a Map or in Points) fails the exchange, as the client would skip it. Ping does not read the body.

-   With `operation=PING`: `any`
    





 |
| **Producer output** | `unchanged` | 

An insert leaves the body unchanged; ping gives a Boolean, true when the server answered.

-   With `operation=PING`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).