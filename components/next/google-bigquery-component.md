# Google BigQuery

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Add rows to a table in Google BigQuery. To run a query, use the [Google BigQuery Standard SQL](google-bigquery-sql-component.md) component.

-   **Category**: Cloud, Big Data
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.20
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-bigquery.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-bigquery.md) (JVM and native)
-   **Run it locally**: `camel infra run google bigquery` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-bigquery</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-bigquery-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-bigquery</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-bigquery` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

This route adds a row to the table `orders` for each JSON file, such as `{"id": "1", "item": "mug"}`:

**Java**

```java
from("file:orders")
    .unmarshal().json()
    .to("google-bigquery:my-project:shop:orders");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <to uri="google-bigquery:my-project:shop:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: google-bigquery:my-project:shop:orders
```

The address has the project, the dataset and the table. The names in the JSON must be the names of the columns, and the table must exist.

Set the project once for all endpoints with `camel.component.google-bigquery.project-id`, and leave it out in the address: `google-bigquery::shop:orders`. The same works for the dataset.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/etc/camel/google-key.json
```

Or set the option `serviceAccountKey=file:/etc/camel/google-key.json` on each endpoint. See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## One Row or Many

 
| Body | What happens |
| --- | --- |
| A `Map` | Adds one row |
| A list of `Map` | Adds all rows in one call, which is much faster |
| The result of an [Aggregate](eips/aggregate-eip.md) with the `GroupedExchangeAggregationStrategy` | Adds the rows of all messages in one call, or in a few when they go to different tables |
| Something else, such as a text | Fails with an `IllegalArgumentException`, and adds nothing |

## Choose the Table in the Route

 
| Header | What it does |
| --- | --- |
| `CamelGoogleBigQueryTableId` | Another table in place of the one in the address |
| `CamelGoogleBigQueryPartitionDecorator` | One partition of the table, such as `20270131` for a day |
| `CamelGoogleBigQueryTableSuffix` | A table with this at the end of its name. BigQuery [makes it from the table in the address](https://cloud.google.com/bigquery/streaming-data-into-bigquery#template-tables) |

This route writes to a table of its own for each day, such as `orders_20270131`:

**Java**

```java
from("direct:order")
    .setHeader("CamelGoogleBigQueryTableSuffix", simple("_${date:now:yyyyMMdd}"))
    .to("google-bigquery:my-project:shop:orders");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelGoogleBigQueryTableSuffix">
    <simple>_${date:now:yyyyMMdd}</simple>
  </setHeader>
  <to uri="google-bigquery:my-project:shop:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelGoogleBigQueryTableSuffix
            expression:
              simple:
                expression: "_${date:now:yyyyMMdd}"
        - to:
            uri: google-bigquery:my-project:shop:orders
```

For new tables, use one table with [partitions](https://cloud.google.com/bigquery/docs/creating-partitioned-tables) in place of this. BigQuery then puts each row into the right partition, and you need no header.

## The Same Row Twice

When a call fails in the middle and Camel sends the rows again, some can be there twice. To avoid this, tell BigQuery which column has a value of its own in each row:

**Java**

```java
from("direct:orders")
    .to("google-bigquery:my-project:shop:orders?useAsInsertId=id");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="google-bigquery:my-project:shop:orders?useAsInsertId=id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: google-bigquery:my-project:shop:orders
            parameters:
              useAsInsertId: id
```

BigQuery remembers these values for about a minute, and drops a row that it has seen. For a single row, the header `CamelGoogleBigQueryInsertId` does the same. Camel does not use it for a list.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like the one of Google. It needs Docker:

```bash
camel infra run google bigquery --background
```

Make a connection to it, in a file next to your route:

_Java-only: the connection to the local server_

```java
import com.google.cloud.NoCredentials;
import com.google.cloud.bigquery.BigQueryOptions;
import org.apache.camel.BindToRegistry;
import org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory;

public class LocalGoogle {

    @BindToRegistry
    public GoogleBigQueryConnectionFactory bigquery() {
        return new GoogleBigQueryConnectionFactory(
                BigQueryOptions.newBuilder()
                    .setHost("http://localhost:4588")
                    .setProjectId("test-project")
                    .setCredentials(NoCredentials.getInstance())
                    .build().getService());
    }
}
```

Then add `connectionFactory=#bigquery` to the endpoints, and use the project `test-project` in the address. The [Google BigQuery Standard SQL](google-bigquery-sql-component.md) component can use it too, such as to create your table first.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google BigQuery endpoint is configured using URI syntax:

```
google-bigquery:projectId:datasetId:tableId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the Google Cloud project of the dataset. The endpoint sets it as the project of the BigQuery client that it creates, and the rows go to the dataset in this project also with a client from a connectionFactory. If empty, such as google-bigquery::mydataset:mytable, the projectId of the component is used. |  | String |
| **datasetId** (common) | **Required** The ID of the BigQuery dataset that holds the table. If empty, such as google-bigquery:myproject::mytable, the datasetId of the component is used. |  | String |
| **tableId** (common) | The ID of the table to insert the rows into. The CamelGoogleBigQueryTableId header replaces it. If neither is set, the exchange fails. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (producer) | **Autowired** The org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory that provides the BigQuery client. If not set, the connectionFactory of the component is used, and if that is not set either, the endpoint creates one from the serviceAccountKey and projectId options. The rows go to the dataset in the projectId of the endpoint, whatever the default project of the client. |  | GoogleBigQueryConnectionFactory |
| **useAsInsertId** (producer) | The name of the field of each row whose value is the insert ID of the row, which BigQuery uses to drop duplicate rows on a best-effort basis. It applies to a Map body and to each Map of a List body. When set, the CamelGoogleBigQueryInsertId header is not used. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **serviceAccountKey** (security) | The location of the JSON key file of the service account to authenticate with Google Cloud, such as a classpath:, file: or https: resource, or base64: followed by the Base64 encoded content of the file. If not set, Application Default Credentials are used. It is not used when a connectionFactory is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-bigquery.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (producer) | **Autowired** The org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory that provides the BigQuery client for the endpoints that do not set their own connectionFactory. |  | GoogleBigQueryConnectionFactory |
| **datasetId** (producer) | The ID of the BigQuery dataset for the endpoints that leave the datasetId of their URI empty, such as google-bigquery:myproject::mytable. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **projectId** (producer) | The ID of the Google Cloud project for the endpoints that leave the projectId of their URI empty, such as google-bigquery::mydataset:mytable. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Google BigQuery component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleBigQueryTableSuffix** (producer) Constant: [`TABLE_SUFFIX`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#TABLE_SUFFIX) | The suffix of a template table: BigQuery inserts the rows into the table whose ID is the table ID followed by this suffix, and creates it with the schema of the table ID table if it does not exist. |  | String |
| **CamelGoogleBigQueryTableId** (producer) Constant: [`TABLE_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#TABLE_ID) | The ID of the table to insert the rows into. It replaces the tableId of the endpoint. In a grouped exchange, it applies to the exchange that has it; an exchange without this header goes to the tableId of the endpoint. |  | String |
| **CamelGoogleBigQueryInsertId** (producer) Constant: [`INSERT_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#INSERT_ID) | The insert ID of the row of a Map body, which BigQuery uses to drop duplicate rows on a best-effort basis. It is not used for a List body, nor when the useAsInsertId option is set. |  | String |
| **CamelGoogleBigQueryPartitionDecorator** (producer) Constant: [`PARTITION_DECORATOR`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#PARTITION_DECORATOR) | The partition of a partitioned table to insert the rows into, such as 20260131 for a day. The producer appends it to the table ID as table$partition. |  | String |

## Message Body

The message body at each side of the Google BigQuery component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map` or `list` | The row to insert as a Map of column names to values, or a List of such Maps for one row each; the exchanges of a grouped aggregation are inserted together. Text such as JSON, bytes, a stream, a POJO, a List with an element that is not a Map, or no body fails: unmarshal it into a Map first. When one exchange of a grouped aggregation has such a body, the grouped exchange fails and none of its rows is inserted. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).