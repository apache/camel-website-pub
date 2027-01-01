# Google BigQuery Standard SQL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run a query in Google BigQuery. To add many rows, use the [Google BigQuery](google-bigquery-component.md) component.

-   **Category**: Cloud, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.23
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

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

This route finds the orders of one customer, and logs each row:

**Java**

```java
from("direct:orders")
    .setHeader("customer", constant("ann"))
    .to("google-bigquery-sql:my-project:select id, item from shop.orders where customer = @customer")
    .split(body())
        .log("${body[item]}");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <setHeader name="customer">
    <constant>ann</constant>
  </setHeader>
  <to uri="google-bigquery-sql:my-project:select id, item from shop.orders where customer = @customer"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[item]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: customer
            expression:
              constant:
                expression: ann
        - to:
            uri: google-bigquery-sql:my-project:select id, item from shop.orders where customer = @customer
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[item]}"
```

The body is a list with one `Map` for each row.

For a long query, use a file in your application: `google-bigquery-sql:my-project:classpath:orders.sql`. Leave the project out of the address when you have set `camel.component.google-bigquery-sql.project-id`.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/etc/camel/google-key.json
```

Or set the option `serviceAccountKey=file:/etc/camel/google-key.json` on each endpoint. See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## Values in the Query

  
| You write | Use it for | How it works |
| --- | --- | --- |
| `@customer` | **Values.** This is the one that you want | Google gets the value apart from the query. So the value cannot change what the query does |
| `${table}` | Names of tables and datasets, where `@` is not possible | Camel puts the text into the query as it is |

-   **The value of `@customer`** comes from the body when this is a `Map`, and from the header `customer` otherwise. BigQuery gets it with its Java type: a text is a `STRING`, and a `Long` is an `INT64`.
    
-   **The value of `${table}`** comes from the header `table`, or from the exchange property with this name.
    

> **Warning**
> Never use `${...}` for data from outside, such as from an HTTP request. Somebody can send a part of a query in it, and read or delete your data. Use `@` for values.

## What You Get

 
| Query | The body after it |
| --- | --- |
| `SELECT` | A list with a `Map` for each row |
| `INSERT`, `UPDATE`, `DELETE` | The number of rows, as a `Long` |
| Others, such as `CREATE TABLE` | No body |

The values in the `Map` are texts, also for numbers: `"42"`. Convert them where you need a number.

  
| BigQuery Type | Java Type | Notes |
| --- | --- | --- |
| INT64 | String | For example `"42"` |
| FLOAT64 | String | For example `"1.5"` |
| NUMERIC, BIGNUMERIC | String |  |
| STRING | String |  |
| BOOL | String | `"true"` or `"false"` |
| BYTES | String | Base64 encoded |
| DATE, DATETIME, TIME | String | ISO 8601 format |
| TIMESTAMP | String | The text BigQuery returns, such as the seconds since the epoch |
| STRUCT (RECORD) | Map<String, Object> | Recursively converted to nested maps |
| ARRAY (REPEATED) | List<Object> | Elements recursively converted based on their type |
| RANGE | Map<String, String> | Map with range start and end values |
| NULL | null |  |

## Large Results

By default, Camel reads all rows of a page into memory. For a large result, read the rows one after the other with `outputType=STREAM_LIST` and a Split with `streaming`:

**Java**

```java
from("direct:allOrders")
    .to("google-bigquery-sql:my-project:select * from shop.orders"
        + "?outputType=STREAM_LIST&pageSize=1000")
    .split(body()).streaming()
        .log("${body[item]}");
```

**XML**

```xml
<route>
  <from uri="direct:allOrders"/>
  <to uri="google-bigquery-sql:my-project:select * from shop.orders?outputType=STREAM_LIST&amp;pageSize=1000"/>
  <split streaming="true">
    <simple>${body}</simple>
    <log message="${body[item]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:allOrders
      steps:
        - to:
            uri: google-bigquery-sql:my-project:select * from shop.orders
            parameters:
              outputType: STREAM_LIST
              pageSize: 1000
        - split:
            streaming: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[item]}"
```

Without `streaming`, the Split reads all rows into memory first.

To get one page for each call, such as for a web page with a _Next_ button, set only `pageSize`. The headers `CamelGoogleBigQueryNextPageToken` and `CamelGoogleBigQueryJobId` then say where to go on. For the next page, send them back as `CamelGoogleBigQueryPageToken` and `CamelGoogleBigQueryJobId`.

## Try It Without an Account

Start a local server with `camel infra run google bigquery`, and use the class from [Google BigQuery](google-bigquery-component.md#_try_it_without_an_account) with `connectionFactory=#bigquery`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google BigQuery Standard SQL endpoint is configured using URI syntax:

```
google-bigquery-sql:projectId:queryString
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the Google Cloud project that runs the query jobs. The endpoint also sets it as the project of the BigQuery client that it creates. If empty, such as google-bigquery-sql::classpath:query.sql, the projectId of the component is used. |  | String |
| **queryString** (common) | **Required** The GoogleSQL (standard SQL) query or statement to run, or a resource with the query, such as classpath:query.sql, loaded when the producer starts. A named query parameter takes its value from the entry of that name of a Map body, else from the header of that name, and a ${name} placeholder is replaced by the text of the header or exchange property of that name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (producer) | **Autowired** The org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory that provides the BigQuery client. If not set, the connectionFactory of the component is used, and if that is not set either, the endpoint creates one from the serviceAccountKey and projectId options. |  | GoogleBigQueryConnectionFactory |
| **outputType** (producer) | 
How the producer returns the rows of a SELECT. SELECT\_LIST returns one page as a List of Maps, with the CamelGoogleBigQueryNextPageToken and CamelGoogleBigQueryJobId headers. STREAM\_LIST returns an Iterator of Maps that fetches all the pages while it is read, and sets no header.

Enum values:

-   SELECT\_LIST
    
-   STREAM\_LIST
    





 | SELECT\_LIST | OutputType |
| **pageSize** (producer) | The maximum number of rows in a page of SELECT results. With 0 or less, BigQuery chooses the page size. | 0 | long |
| **pageToken** (producer) | The token of the page of SELECT results to return, from the CamelGoogleBigQueryNextPageToken header of a previous call. If not set, the first page is returned. The CamelGoogleBigQueryPageToken header replaces it. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **serviceAccountKey** (security) | The location of the JSON key file of the service account to authenticate with Google Cloud, such as a classpath:, file: or https: resource, or base64: followed by the Base64 encoded content of the file. If not set, Application Default Credentials are used. It is not used when a connectionFactory is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-bigquery-sql.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (producer) | **Autowired** The org.apache.camel.component.google.bigquery.GoogleBigQueryConnectionFactory that provides the BigQuery client for the endpoints that do not set their own connectionFactory. |  | GoogleBigQueryConnectionFactory |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **projectId** (producer) | The ID of the Google Cloud project for the endpoints that leave the projectId of their URI empty, such as google-bigquery-sql::classpath:query.sql. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Google BigQuery Standard SQL component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleBigQueryTranslatedQuery** (producer) Constant: [`TRANSLATED_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#TRANSLATED_QUERY) | The query that the producer sends to BigQuery, after it has replaced the ${name} placeholders. The producer sets it. |  | String |
| **CamelGoogleBigQueryJobId** (producer) Constant: [`JOB_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#JOB_ID) | The ID of a query job. When set, the producer does not run the query but waits for this job and returns its result, for example to read the next page with the CamelGoogleBigQueryPageToken header. The producer sets it after a SELECT with the SELECT\_LIST output type. |  | JobId |
| **CamelGoogleBigQueryPageToken** (producer) Constant: [`PAGE_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#PAGE_TOKEN) | The token of the page of SELECT results to return, from the CamelGoogleBigQueryNextPageToken header of a previous call. It replaces the pageToken option. Send it with the CamelGoogleBigQueryJobId header of that call, so the page is read from the same job. |  | String |
| **CamelGoogleBigQueryNextPageToken** (producer) Constant: [`NEXT_PAGE_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-google-bigquery/latest/org/apache/camel/component/google/bigquery/GoogleBigQueryConstants.html#NEXT_PAGE_TOKEN) | The token of the next page of SELECT results, or null for the last page. The producer sets it with the SELECT\_LIST output type. Send it in the CamelGoogleBigQueryPageToken header to read the next page. |  | String |

## Message Body

The message body at each side of the Google BigQuery Standard SQL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The query is set on the endpoint. A Map body gives the values of the @name parameters, before the headers of the same name; any other body is ignored. |
| **Producer output** | `list`, `value` or `null` | 
For a SELECT the rows of the page, a Map per row whose scalar values are the text BigQuery returns, with the next page token and the job id in headers; with outputType=STREAM\_LIST an Iterator of those Maps over all pages. For a DML statement the number of affected rows as a Long, and no body for another statement, such as DDL (CREATE TABLE), which has no such number.

-   With `outputType=STREAM_LIST`: `iterator`, `value` or `null`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).