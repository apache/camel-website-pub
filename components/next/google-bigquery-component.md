# Google BigQuery

**Since Camel 2.20**

**Only producer is supported**

The Google Bigquery component provides access to [Cloud BigQuery Infrastructure](https://cloud.google.com/bigquery/) via the [Google Client Services API](https://developers.google.com/api-client-library/java/apis/bigquery/v2).

The current implementation does not use gRPC.

The current implementation does not support querying BigQuery, i.e., is a producer only.

Maven users will need to add the following dependency to their pom.xml for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-bigquery</artifactId>
    <!-- use the same version as your Camel core version -->
    <version>x.x.x</version>
</dependency>
```

## Authentication Configuration

Google BigQuery component authentication is targeted for use with the GCP Service Accounts. For more information, please refer to [Google Cloud Platform Auth Guide](https://cloud.google.com/docs/authentication)

Google security credentials can be set explicitly by providing the path to the GCP credentials file location.

Or they are set implicitly, where the connection factory falls back on [Application Default Credentials](https://developers.google.com/identity/protocols/application-default-credentials#howtheywork).

When you have the **service account key**, you can provide authentication credentials to your application code. Google security credentials can be set through the component endpoint:

_Java-only: constructing the endpoint URI as a Java string_

```java
String endpoint = "google-bigquery://project-id:datasetId[:tableId]?serviceAccountKey=/home/user/Downloads/my-key.json";
```

You can also use the base64 encoded content of the authentication credentials file if you don’t want to set a file system path.

_Java-only: constructing the endpoint URI with base64 credentials_

```java
String endpoint = "google-bigquery://project-id:datasetId[:tableId]?serviceAccountKey=base64:<base64 encoded>";
```

Or by setting the environment variable `GOOGLE_APPLICATION_CREDENTIALS` :

export GOOGLE\_APPLICATION\_CREDENTIALS="/home/user/Downloads/my-key.json"

## URI Format

google-bigquery://project-id:datasetId\[:tableId\]?\[options\]

The `projectId` and `datasetId` options of the component are the defaults of the endpoints that leave them empty in the URI: with both set on the component, `google-bigquery:::mytable` inserts into `mytable` of that project and dataset, and `google-bigquery::mydataset:mytable` uses only the project of the component.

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

The Google BigQuery component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (producer) | **Autowired** The org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory that provides the BigQuery client for the endpoints that do not set their own connectionFactory. |  | GoogleBigQueryConnectionFactory |
| **datasetId** (producer) | The ID of the BigQuery dataset for the endpoints that leave the datasetId of their URI empty, such as google-bigquery:myproject::mytable. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **projectId** (producer) | The ID of the Google Cloud project for the endpoints that leave the projectId of their URI empty, such as google-bigquery::mydataset:mytable. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Google BigQuery endpoint is configured using URI syntax:

google-bigquery:projectId:datasetId:tableId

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

## Usage

### Producer Endpoints

Producer endpoints can accept and deliver to BigQuery individual and grouped exchanges alike. Grouped exchanges have `Exchange.GROUPED_EXCHANGE` property set.

Google BigQuery producer will send a grouped exchange in a single api call unless different table ids, table suffix or partition decorators are specified. In that case, it will break it down to ensure data is written to the correct table, suffix or partition decorator. Each of the `CamelGoogleBigQueryTableId`, `CamelGoogleBigQueryTableSuffix` and `CamelGoogleBigQueryPartitionDecorator` headers applies only to the exchange that has it: an exchange of the group without the table id header goes to the `tableId` of the endpoint.

Google BigQuery endpoint expects the payload to be either a map or list of maps. A payload containing a map will insert a single row, and a payload containing a list of maps will insert a row for each entry in the list.

Any other payload, such as a list with an element that is not a map, fails the exchange with an `IllegalArgumentException`. When one exchange of a grouped exchange has such a payload, or has no table id, the grouped exchange fails and none of its rows is inserted.

### Template tables

Reference: [https://cloud.google.com/bigquery/streaming-data-into-bigquery#template-tables](https://cloud.google.com/bigquery/streaming-data-into-bigquery#template-tables)

Templated tables can be specified using the `GoogleBigQueryConstants.TABLE_SUFFIX` header.

I.e. the following route will create tables and insert records sharded on a per-day basis:

-   Java
    
-   YAML
    

```java
from("direct:start")
  .setHeader(GoogleBigQueryConstants.TABLE_SUFFIX, simple("_${date:now:yyyyMMdd}"))
  .to("google-bigquery:my-project:sampleDataset:sampleTable")
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelGoogleBigQueryTableSuffix
            expression:
              simple:
                expression: "_${date:now:yyyyMMdd}"
        - to:
            uri: google-bigquery:my-project:sampleDataset:sampleTable
```

Note it is recommended to use partitioning for this use case.

### Partitioning

Reference: [https://cloud.google.com/bigquery/docs/creating-partitioned-tables](https://cloud.google.com/bigquery/docs/creating-partitioned-tables)

Partitioning is specified when creating a table and if set data will be automatically partitioned into separate tables. When inserting data a specific partition can be specified by setting the `GoogleBigQueryConstants.PARTITION_DECORATOR` header on the exchange.

### Ensuring data consistency

Reference: [https://cloud.google.com/bigquery/streaming-data-into-bigquery#dataconsistency](https://cloud.google.com/bigquery/streaming-data-into-bigquery#dataconsistency)

An insert id can be set on the exchange with the header `GoogleBigQueryConstants.INSERT_ID` or by specifying query parameter `useAsInsertId`. As an insert id need to be specified per row inserted the exchange header can’t be used when the payload is a list. If the payload is a list the `GoogleBigQueryConstants.INSERT_ID` will be ignored. In that case use the query parameter `useAsInsertId`.