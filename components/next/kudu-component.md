# Kudu

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write rows into [Apache Kudu](https://kudu.apache.org/) and read them. Kudu is a database for large tables that change all the time and are analysed at the same time.

-   **Category**: Database, IoT, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/kudu.md), [Quarkus](../../camel-quarkus/next/reference/extensions/kudu.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kudu</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kudu-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-kudu</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-kudu` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route stores an order. The second one reads the whole table:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST")
    .unmarshal().json()
    .to("kudu:localhost:7051/orders?operation=UPSERT")
    .setBody(constant("stored"));

from("timer:report?period=60000")
    .to("kudu:localhost:7051/orders?operation=SCAN")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
    <unmarshal>
      <json/>
    </unmarshal>
    <to uri="kudu:localhost:7051/orders?operation=UPSERT"/>
    <setBody>
      <constant>stored</constant>
    </setBody>
  </route>
  <route>
    <from uri="timer:report?period=60000"/>
    <to uri="kudu:localhost:7051/orders?operation=SCAN"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: kudu:localhost:7051/orders
            parameters:
              operation: UPSERT
        - setBody:
            expression:
              constant:
                expression: stored

- route:
    from:
      uri: timer:report
      parameters:
        period: 60000
      steps:
        - to:
            uri: kudu:localhost:7051/orders
            parameters:
              operation: SCAN
        - log:
            message: "${body}"
```

```bash
curl -H 'Content-Type: application/json' http://localhost:8080/orders \
  -d '{"id": 1, "customer": "anna", "total": 25.5}'
```

It writes `[{total=25.5, id=1, customer=anna}]`.

The address is the one of the Kudu master. The [quickstart](https://kudu.apache.org/docs/quickstart.html) of Kudu shows how to start one on your machine. The table must be there, see [Make a Table](#_make_a_table).

## Operations

`operation` has no default. A row is a `Map`, with the names of the columns and their values.

  
| operation | What it does | The body after it |
| --- | --- | --- |
| `INSERT` | Adds the row in the body. Fails when the key is already there | Stays |
| `UPSERT` | Adds the row, or changes it when the key is there | Stays |
| `UPDATE` | Changes the row. Fails when there is no such key | Stays |
| `DELETE` | Deletes the row with this key. Other columns in the `Map` do not matter | Stays |
| `SCAN` | Reads the table | A `List` with a `Map` for each row |
| `CREATE_TABLE` | Makes the table | Stays |

-   One message is one row. For many rows, use the [Split](eips/split-eip.md) EIP
    
-   Use the exact type of the column. For a column of the type `DOUBLE`, `25` fails with `Value type does not match column type`, and `25.0` works
    
-   A name that is not a column of the table fails the message
    

## Read Only Some Rows

Headers say which rows and columns you want. This gives the customers with an order of more than 20 EUR, but not more than ten:

**Java**

```java
from("direct:large")
    .setHeader("CamelKuduScanColumnNames")
        .groovy("['customer']")
    .setHeader("CamelKuduScanPredicate").groovy("""
        import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
        import org.apache.kudu.Type
        import org.apache.kudu.client.KuduPredicate
        def total = new ColumnSchemaBuilder('total', Type.DOUBLE).build()
        KuduPredicate.newComparisonPredicate(
            total, KuduPredicate.ComparisonOp.GREATER, 20.0d)""")
    .setHeader("CamelKuduScanLimit", constant("10"))
    .to("kudu:localhost:7051/orders?operation=SCAN")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:large"/>
  <setHeader name="CamelKuduScanColumnNames">
    <groovy>['customer']</groovy>
  </setHeader>
  <setHeader name="CamelKuduScanPredicate">
    <groovy>
      import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
      import org.apache.kudu.Type
      import org.apache.kudu.client.KuduPredicate
      def total = new ColumnSchemaBuilder('total', Type.DOUBLE).build()
      KuduPredicate.newComparisonPredicate(
          total, KuduPredicate.ComparisonOp.GREATER, 20.0d)
    </groovy>
  </setHeader>
  <setHeader name="CamelKuduScanLimit">
    <constant>10</constant>
  </setHeader>
  <to uri="kudu:localhost:7051/orders?operation=SCAN"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:large
      steps:
        - setHeader:
            name: CamelKuduScanColumnNames
            expression:
              groovy:
                expression: "['customer']"
        - setHeader:
            name: CamelKuduScanPredicate
            expression:
              groovy:
                expression: |-
                  import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
                  import org.apache.kudu.Type
                  import org.apache.kudu.client.KuduPredicate
                  def total = new ColumnSchemaBuilder('total', Type.DOUBLE).build()
                  KuduPredicate.newComparisonPredicate(
                      total, KuduPredicate.ComparisonOp.GREATER, 20.0d)
        - setHeader:
            name: CamelKuduScanLimit
            expression:
              constant:
                expression: "10"
        - to:
            uri: kudu:localhost:7051/orders
            parameters:
              operation: SCAN
        - log:
            message: "${body}"
```

All rows of the answer are in the memory at the same time. So do not read a large table without a limit.

With the Camel CLI, add `--dep=camel:kudu`, as the script uses classes of Kudu.

## Make a Table

**Java**

```java
from("timer:setup?repeatCount=1")
    .setHeader("CamelKuduSchema").groovy("""
        import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
        import org.apache.kudu.Schema
        import org.apache.kudu.Type
        new Schema([
            new ColumnSchemaBuilder('id', Type.INT32).key(true).build(),
            new ColumnSchemaBuilder('customer', Type.STRING).build(),
            new ColumnSchemaBuilder('total', Type.DOUBLE).build()])""")
    .setHeader("CamelKuduTableOptions").groovy("""
        import org.apache.kudu.client.CreateTableOptions
        new CreateTableOptions().addHashPartitions(['id'], 2).setNumReplicas(1)""")
    .to("kudu:localhost:7051/orders?operation=CREATE_TABLE");
```

**XML**

```xml
<route>
  <from uri="timer:setup?repeatCount=1"/>
  <setHeader name="CamelKuduSchema">
    <groovy>
      import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
      import org.apache.kudu.Schema
      import org.apache.kudu.Type
      new Schema([
          new ColumnSchemaBuilder('id', Type.INT32).key(true).build(),
          new ColumnSchemaBuilder('customer', Type.STRING).build(),
          new ColumnSchemaBuilder('total', Type.DOUBLE).build()])
    </groovy>
  </setHeader>
  <setHeader name="CamelKuduTableOptions">
    <groovy>
      import org.apache.kudu.client.CreateTableOptions
      new CreateTableOptions().addHashPartitions(['id'], 2).setNumReplicas(1)
    </groovy>
  </setHeader>
  <to uri="kudu:localhost:7051/orders?operation=CREATE_TABLE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:setup
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelKuduSchema
            expression:
              groovy:
                expression: |-
                  import org.apache.kudu.ColumnSchema.ColumnSchemaBuilder
                  import org.apache.kudu.Schema
                  import org.apache.kudu.Type
                  new Schema([
                      new ColumnSchemaBuilder('id', Type.INT32).key(true).build(),
                      new ColumnSchemaBuilder('customer', Type.STRING).build(),
                      new ColumnSchemaBuilder('total', Type.DOUBLE).build()])
        - setHeader:
            name: CamelKuduTableOptions
            expression:
              groovy:
                expression: |-
                  import org.apache.kudu.client.CreateTableOptions
                  new CreateTableOptions().addHashPartitions(['id'], 2).setNumReplicas(1)
        - to:
            uri: kudu:localhost:7051/orders
            parameters:
              operation: CREATE_TABLE
```

-   The key columns come first
    
-   The options must say how Kudu divides the table, here into two parts by the `id`
    
-   One copy of the data (`setNumReplicas(1)`) is for tests. Without this line, Kudu wants three servers
    
-   The message fails when the table is already there
    

## The exact rules

The rest of the page is for looking up.

## When a Row Is Not Written

The producer fails the exchange with a `KuduRowErrorException` when the answer to an insert, delete, update or upsert carries a row error. Its `getRowError()` returns the row error of the Kudu client, whose status tells the kind of error. There are two cases:

-   a row that Kudu rejected: an insert of a row whose key is already in the table, or an update or a delete of a row that is not in the table. The row was not written. Use the `upsert` operation to write a row whether it exists or not.
    
-   a request that failed, for example because it timed out or because no tablet server could be reached. The Kudu client reports it the same way. In this case it is not known whether the row was written.
    

## A Client of Your Own

Each endpoint makes a client for its address. For several masters, or other times to wait, make a `KuduClient` yourself. When the registry has one, Camel uses it for all endpoints, and the address in the URI does not matter any more.

## URI format

```
kudu:host:port/tableName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kudu endpoint is configured using URI syntax:

```
kudu:host:port/tableName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address of the Kudu master. The endpoint creates its Kudu client for this host and port, unless the kuduClient component option is set. |  | String |
| **port** (common) | **Required** The RPC port of the Kudu master, which is 7051 in a default Kudu installation. |  | String |
| **tableName** (common) | **Required** The name of the Kudu table that the operation reads, writes or creates. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
**Required** The operation that the producer performs on the table. INSERT, UPDATE, UPSERT and DELETE write the one row in the Map of the message body, CREATE\_TABLE creates the table from the CamelKuduSchema and CamelKuduTableOptions headers, and SCAN puts the rows of the table in the message body. There is no default: the endpoint fails to start when the option is not set.

Enum values:

-   INSERT
    
-   DELETE
    
-   UPDATE
    
-   UPSERT
    
-   CREATE\_TABLE
    
-   SCAN
    





 |  | KuduOperations |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kudu.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **kuduClient** (advanced) | **Autowired** To use a custom org.apache.kudu.client.KuduClient for all the endpoints of this component. When it is set or autowired, the endpoints do not create a client for the host and port of their URI, and do not shut the client down when they stop. |  | KuduClient |

## Message Headers

The Kudu component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKuduSchema** (producer) Constant: [`CAMEL_KUDU_SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-kudu/latest/org/apache/camel/component/kudu/KuduConstants.html#CAMEL_KUDU_SCHEMA) | The org.apache.kudu.Schema with the columns of the table that the CREATE\_TABLE operation creates. Required for CREATE\_TABLE. |  | Schema |
| **CamelKuduTableOptions** (producer) Constant: [`CAMEL_KUDU_TABLE_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-kudu/latest/org/apache/camel/component/kudu/KuduConstants.html#CAMEL_KUDU_TABLE_OPTIONS) | The options of the table that the CREATE\_TABLE operation creates, such as its partitioning and its number of replicas. Required for CREATE\_TABLE, and the options must set range or hash partitioning. |  | CreateTableOptions |
| **CamelKuduScanColumnNames** (producer) Constant: [`CAMEL_KUDU_SCAN_COLUMN_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-kudu/latest/org/apache/camel/component/kudu/KuduConstants.html#CAMEL_KUDU_SCAN_COLUMN_NAMES) | The names of the columns that the SCAN operation returns for each row. If not set, the scan returns all the columns of the table. |  | List |
| **CamelKuduScanPredicate** (producer) Constant: [`CAMEL_KUDU_SCAN_PREDICATE`](https://javadoc.io/doc/org.apache.camel/camel-kudu/latest/org/apache/camel/component/kudu/KuduConstants.html#CAMEL_KUDU_SCAN_PREDICATE) | The predicate on a column that the rows of the SCAN operation must match. If not set, the scan returns all the rows of the table. |  | KuduPredicate |
| **CamelKuduScanLimit** (producer) Constant: [`CAMEL_KUDU_SCAN_LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-kudu/latest/org/apache/camel/component/kudu/KuduConstants.html#CAMEL_KUDU_SCAN_LIMIT) | The maximum number of rows that the SCAN operation returns. The value is converted to a long, so an Integer or a String such as 10 works too. If not set, the number of rows is not limited. |  | long |

## Message Body

The message body at each side of the Kudu component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map` | 
For insert, update, upsert and delete: a Map of the column names and their values, one row, each value of the Java type of its column (a String for an INT32 column fails); delete uses only the key columns. Text such as JSON, a List or a POJO fails: unmarshal it into a Map first. Scan and create\_table do not read the body: they take the CamelKuduScan\* and the CamelKuduSchema and CamelKuduTableOptions headers. The operation must be set.

-   With `operation=SCAN`: `any`
    
-   With `operation=CREATE_TABLE`: `any`
    





 |
| **Producer output** | `unchanged` | 

Scan gives a List of the rows, each a Map of the column names and their values, an empty List for no rows. The other operations leave the body unchanged.

-   With `operation=SCAN`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).