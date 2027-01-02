# InfluxDB2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write measured values with their time, such as temperatures or the load of a server, to [InfluxDB](https://www.influxdata.com/) 2.

For InfluxDB 1, use [InfluxDB](influxdb-component.md).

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

## Example

Store the temperature of the kitchen every ten seconds:

**Java**

```java
from("timer:measure?period=10000")
    .setBody().groovy("""
        ['CamelInfluxDB2MeasurementName': 'kitchen',
         temperature: 20 + Math.random() * 5d]""")
    .to("influxdb2:influx?org=shop&bucket=sensors");
```

**XML**

```xml
<route>
  <from uri="timer:measure?period=10000"/>
  <setBody>
    <groovy>
      ['CamelInfluxDB2MeasurementName': 'kitchen',
       temperature: 20 + Math.random() * 5d]
    </groovy>
  </setBody>
  <to uri="influxdb2:influx?org=shop&amp;bucket=sensors"/>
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
                  ['CamelInfluxDB2MeasurementName': 'kitchen',
                   temperature: 20 + Math.random() * 5d]
        - to:
            uri: influxdb2:influx
            parameters:
              org: shop
              bucket: sensors
```

`influx` is the client, which knows the address and the login:

```properties
camel.beans.influx = #class:com.influxdb.client.InfluxDBClientFactory#create('http://localhost:8086', '{{env:INFLUX_TOKEN}}')
```

-   `CamelInfluxDB2MeasurementName` is the name of the measurement. All other entries are values
    
-   InfluxDB adds the time when it gets the value
    
-   When `shop` or `sensors` does not exist, Camel makes it at the start. The token needs the right for this
    

## Tags, Times and Many Values

A `Map` only has values. To add tags, which you can search for, or your own time, send a line in the [line protocol](https://docs.influxdata.com/influxdb/v2/reference/syntax/line-protocol/) of InfluxDB:

**Java**

```java
from("direct:measure")
    .setBody().groovy("""
        import org.apache.camel.component.influxdb2.data.Record
        Record.fromString("temperature,room=${headers.room} value=${headers.value}")""")
    .to("influxdb2:influx?org=shop&bucket=sensors&writePrecision=s");
```

**XML**

```xml
<route>
  <from uri="direct:measure"/>
  <setBody>
    <groovy>
      import org.apache.camel.component.influxdb2.data.Record
      Record.fromString("temperature,room=${headers.room} value=${headers.value}")
    </groovy>
  </setBody>
  <to uri="influxdb2:influx?org=shop&amp;bucket=sensors&amp;
           writePrecision=s"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:measure
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  import org.apache.camel.component.influxdb2.data.Record
                  Record.fromString("temperature,room=${headers.room} value=${headers.value}")
        - to:
            uri: influxdb2:influx
            parameters:
              org: shop
              bucket: sensors
              writePrecision: s
```

`temperature` is the measurement, `room` is a tag, and `value` is a value. A time comes at the end, after a space. `writePrecision=s` says that it is in seconds.

Each message is one request. For many values, collect them first, such as with the [Aggregate](eips/aggregate-eip.md) EIP, and send one of these:

 
| Body | What is in it |
| --- | --- |
| `Record`, `Records` | One or many lines of text |
| `Point`, `Points` | One or many objects of the Java client, with tags and a time |
| `Measurement`, `Measurements` | One or many objects of your own class, with the annotations of the Java client |

## When a Write Fails

The route waits until InfluxDB has answered. When InfluxDB does not take the value, or cannot be reached, the route fails with a `CamelInfluxDb2Exception`, and your [error handler](../../manual/error-handler.md) can try again.

A value of `null`, `NaN` or infinite is left out. When nothing else is in the message, the route fails.

## The exact rules

The rest of the page is for looking up.

## What Happens at the Start

-   With `autoCreateOrg=true` and `autoCreateBucket=true`, which are the defaults, Camel looks for the organization and the bucket, and makes what is missing. InfluxDB must run at this time
    
-   With only `autoCreateOrg=false`, the organization must exist. Otherwise, the route does not start
    
-   With both set to `false`, Camel does not ask InfluxDB at the start. The route starts while InfluxDB is down, and a wrong name fails the write
    

## Look if the Server Works

With `operation=ping`, the body is `true` or `false`.

## URI format

```
influxdb2:connectionBean[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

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