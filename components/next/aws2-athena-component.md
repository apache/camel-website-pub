# AWS Athena

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask questions in SQL about files in S3, such as CSV, JSON or Parquet files. Amazon Athena reads the files where they are, so you need no database.

-   **Category**: Cloud, Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.4
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-athena.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-athena.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-athena</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-athena-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-athena</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-athena` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (37) | [Component Options](#_generated_component) (40) | [Message Headers](#_generated_headers) (23) | [Message Body](#_generated_body)

## Example

This route counts the orders of each shop, waits for the answer, and reads it:

**Java**

```java
from("direct:report")
    .setHeader("CamelAwsAthenaQueryString",
        constant("SELECT shop, count(*) AS orders"
            + " FROM orders GROUP BY shop"))
    .to("aws2-athena:report?database=shop"
        + "&outputLocation=s3://my-results/reports/&waitTimeout=60000")
    .to("aws2-athena:report?operation=getQueryResults"
        + "&outputType=SelectList")
    .log("${body.resultSet.rows}");
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <setHeader name="CamelAwsAthenaQueryString">
    <constant>SELECT shop, count(*) AS orders FROM orders GROUP BY shop</constant>
  </setHeader>
  <to uri="aws2-athena:report?database=shop&amp;outputLocation=s3://my-results/reports/&amp;waitTimeout=60000"/>
  <to uri="aws2-athena:report?operation=getQueryResults&amp;outputType=SelectList"/>
  <log message="${body.resultSet.rows}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - setHeader:
            name: CamelAwsAthenaQueryString
            expression:
              constant:
                expression: SELECT shop, count(*) AS orders FROM orders GROUP BY shop
        - to:
            uri: aws2-athena:report
            parameters:
              database: shop
              outputLocation: s3://my-results/reports/
              waitTimeout: 60000
        - to:
            uri: aws2-athena:report
            parameters:
              operation: getQueryResults
              outputType: SelectList
        - log:
            message: "${body.resultSet.rows}"
```

A query takes some seconds, so you need two steps:

1.  The first step starts the query, and waits up to one minute until it is done. This is the operation `startQueryExecution`, the default one.
    
2.  The second step reads the rows. It knows which query, as the first step has put its ID into the header `CamelAwsAthenaQueryExecutionId`.
    

Athena writes each result as a file to S3. Say where with `outputLocation`, and end it with a `/`. You can leave it out when your workgroup in Athena has a place for the results. The word `report` after the colon is only a label.

## Check That the Query Worked

> **Warning**
> A query that fails, or that is not done in time, does **not** fail your route. Check the header `CamelAwsAthenaQueryExecutionState`.

**Java**

```java
from("direct:safe")
    .to("aws2-athena:report?database=shop"
        + "&outputLocation=s3://my-results/reports/&waitTimeout=60000")
    .filter(simple(
        "${header.CamelAwsAthenaQueryExecutionState} != 'SUCCEEDED'"))
        .throwException(IllegalStateException.class,
            "The query has the state "
                + "${header.CamelAwsAthenaQueryExecutionState}")
    .end()
    .to("aws2-athena:report?operation=getQueryResults&outputType=SelectList");
```

**XML**

```xml
<route>
  <from uri="direct:safe"/>
  <to uri="aws2-athena:report?database=shop&amp;outputLocation=s3://my-results/reports/&amp;waitTimeout=60000"/>
  <filter>
    <simple>${header.CamelAwsAthenaQueryExecutionState} != 'SUCCEEDED'</simple>
    <throwException exceptionType="java.lang.IllegalStateException"
        message="The query has the state ${header.CamelAwsAthenaQueryExecutionState}"/>
  </filter>
  <to uri="aws2-athena:report?operation=getQueryResults&amp;outputType=SelectList"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:safe
      steps:
        - to:
            uri: aws2-athena:report
            parameters:
              database: shop
              outputLocation: s3://my-results/reports/
              waitTimeout: 60000
        - filter:
            expression:
              simple:
                expression: "${header.CamelAwsAthenaQueryExecutionState} != 'SUCCEEDED'"
            steps:
              - throwException:
                  exceptionType: java.lang.IllegalStateException
                  message: "The query has the state ${header.CamelAwsAthenaQueryExecutionState}"
        - to:
            uri: aws2-athena:report
            parameters:
              operation: getQueryResults
              outputType: SelectList
```

The state is `SUCCEEDED`, `FAILED`, `CANCELLED`, or `RUNNING` and `QUEUED` when the time was too short. The reason is in `${body.queryExecution.status.stateChangeReason}`.

### Wait and Try Again

Without `waitTimeout`, Camel only starts the query and goes on. The body is then empty, and the ID is in the header.

  
| Option | Default | What it does |
| --- | --- | --- |
| `waitTimeout` | `0` | How long to wait for the query, in milliseconds |
| `initialDelay` | `1000` | The time before the first look at the state |
| `delay` | `2000` | The time between two looks |
| `maxAttempts` | `1` | How many times to start the query when it fails. `1` means no second time |
| `retry` | `never` | Which failures start it again: `retryable` when AWS says that it can work later, `generic` for an error inside Athena, `exhausted` when the query needed more than Athena had, or `always`. Use a comma between them |
| `resetWaitTimeoutOnRetry` | `true` | Each start gets the whole `waitTimeout` |

For example, `waitTimeout=60000&maxAttempts=3&retry=retryable,generic`. A query that only takes too long is not started again. The header `CamelAwsAthenaStartQueryExecutionAttempts` says how often Camel has started the query.

## Read the Result

The option `outputType` says how you get the rows:

  
| Output type | The body | Use it for |
| --- | --- | --- |
| `StreamList` (the default) | The pages of the result, which Camel reads one by one while you split | Large results |
| `SelectList` | One page, with up to 1000 rows | Small results |
| `S3Pointer` | The path of the CSV file in S3, as a text | Working with the file |
> **Note**
> The first row of a `SELECT` has the names of the columns, and not data. All values are texts.

A page is an object of the AWS library. In Java, this route makes a list of texts from each row, one page at a time:

_Java-only: the rows are objects of the AWS library_

```java
from("direct:allRows")
    .to("aws2-athena:report?operation=getQueryResults")
    .split(body()).streaming()
        .process(e -> {
            var page = e.getMessage().getBody(GetQueryResultsResponse.class);
            List<List<String>> rows = page.resultSet().rows().stream()
                .map(row -> row.data().stream().map(Datum::varCharValue).toList())
                .toList();
            e.getMessage().setBody(rows);
        })
        .log("${body}");
```

With `SelectList`, `CamelAwsAthenaIsTruncated` is `true` when there are more rows. Call the same step again for the next page, as the header `CamelAwsAthenaNextToken` is already there.

### Work with the File

The result is also a CSV file in S3. `getQueryResults` with `outputType=S3Pointer` gives you its path, such as `s3://my-results/reports/5f1c….csv`. The path is also in the header `CamelAwsAthenaOutputLocation` after a query that Camel has waited for. Read the file with [AWS S3](aws2-s3-component.md).

The path is there before the file is complete. So check the state first.

## Where the SQL Comes From

Camel takes the first one that it finds:

1.  The body, but only with `useMessageBodyForSql=true`
    
2.  The header `CamelAwsAthenaQueryString`
    
3.  The option `queryString`
    

Without any of them, the route fails.

> **Caution**
> Do not put text from outside into the SQL, such as `WHERE shop = '${header.shop}'`. Somebody could send SQL instead of a name. Check the value first, for example that it is a number or one of a few known names.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-athena.use-default-credentials-provider = true
camel.component.aws2-athena.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `athena:StartQueryExecution`, `athena:GetQueryExecution` and `athena:GetQueryResults`.

It also needs rights on the files: to read your data and the tables in AWS Glue, and to write to the bucket of the results.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsAthenaOperation`. The names of all headers start with `CamelAwsAthena`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `startQueryExecution` | Starts a query, and can wait for it. The body is then the state of the query | `QueryString`, `Database`, `OutputLocation`, `WorkGroup`, `WaitTimeout`, `ClientRequestToken` |
| `getQueryExecution` | Asks for the state of a query | `QueryExecutionId` |
| `getQueryResults` | Reads the result of a query | `QueryExecutionId`, `OutputType`, `MaxResults`, `NextToken` |
| `listQueryExecutions` | Lists the IDs of the latest queries of a workgroup | `WorkGroup`, `MaxResults`, `NextToken` |

A header wins over the option with the same name. Camel does not use a result as input by mistake: the path of the last result in `CamelAwsAthenaOutputLocation` is not the place for the next one.

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Athena endpoint is configured using URI syntax:

```
aws2-athena:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **database** (producer) | The name of the database that startQueryExecution runs the query in, sent as the database of the query execution context. If not set, no database is sent. The CamelAwsAthenaDatabase header takes precedence over this option. |  | String |
| **delay** (producer) | The time in milliseconds between two checks of the state of the query, after the first one. Used only when waitTimeout is above 0. The CamelAwsAthenaDelay header takes precedence over this option. | 2000 | long |
| **initialDelay** (producer) | The time in milliseconds before startQueryExecution checks the state of the query for the first time; the checks after a retry wait delay instead. Used only when waitTimeout is above 0. The CamelAwsAthenaInitialDelay header takes precedence over this option. | 1000 | long |
| **maxAttempts** (producer) | The maximum number of times that startQueryExecution starts the query; 1, the default, makes no retries. The query is started again only when it completed without success and the failure matches the retry option, which requires waitTimeout above 0. A query still running when waitTimeout is up is not started again. A value below 1 fails the exchange. The CamelAwsAthenaMaxAttempts header takes precedence over this option. | 1 | int |
| **maxResults** (producer) | The maximum number of results that one request returns: rows for getQueryResults (1 to 1000), query execution IDs for listQueryExecutions (0 to 50). With outputType StreamList, it is the size of each page. If not set, Athena uses its own default. The CamelAwsAthenaMaxResults header takes precedence over this option. |  | Integer |
| **nextToken** (producer) | The token of the page of results to read, which is the NextToken of an earlier response of getQueryResults or listQueryExecutions. If not set, the first page is read. The CamelAwsAthenaNextToken header takes precedence over this option. |  | String |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsAthenaOperation header takes precedence over this option.

Enum values:

-   getQueryExecution
    
-   getQueryResults
    
-   listQueryExecutions
    
-   startQueryExecution
    





 | startQueryExecution | Athena2Operations |
| **outputLocation** (producer) | The location in Amazon S3 where startQueryExecution stores the query results, such as s3://path/to/query/bucket/, ending with a forward slash. If neither this option nor the CamelAwsAthenaOutputLocation header (which takes precedence) is set, Athena uses the workgroup’s output location when the workgroup enforces its own configuration, or fails with an InvalidRequestException if the workgroup has no location configured. |  | String |
| **outputType** (producer) | 

How getQueryResults returns the results. StreamList, the default, returns a GetQueryResultsIterable that pages through all results, calling Athena as it is read. SelectList returns one page as a GetQueryResultsResponse, at most 1000 rows, and sets the CamelAwsAthenaNextToken header to the token of the next page. S3Pointer returns the S3 location of the results file as text. The CamelAwsAthenaOutputType header takes precedence over this option.

Enum values:

-   StreamList
    
-   SelectList
    
-   S3Pointer
    





 | StreamList | Athena2OutputType |
| **overrideEndpoint** (producer) | Whether the client sends its requests to the URI of uriEndpointOverride instead of the endpoint of the AWS region. Without uriEndpointOverride this option has no effect. | false | boolean |
| **queryExecutionId** (producer) | The ID of the query execution that getQueryExecution and getQueryResults read. The CamelAwsAthenaQueryExecutionId header, which startQueryExecution sets, takes precedence over this option. These operations fail if neither is set. |  | String |
| **queryString** (producer) | The SQL query to run. The CamelAwsAthenaQueryString header takes precedence over this option, and when useMessageBodyForSql is enabled, so does a non-empty message body. Except for simple queries, prefer setting the query in the header to avoid having to deal with URL encoding issues. |  | String |
| **region** (producer) | 

The AWS region of Athena, as a lowercase region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, such as the aws.region system property or the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **resetWaitTimeoutOnRetry** (producer) | Whether waitTimeout starts again with each attempt of the query. If true, each attempt waits up to waitTimeout, so the total wait can reach waitTimeout times maxAttempts. If false, waitTimeout is the limit for all attempts together, counted from the first start. The CamelAwsAthenaResetWaitTimeoutOnRetry header takes precedence over this option. | true | boolean |
| **retry** (producer) | 

Which failures of a completed query make startQueryExecution start it again, as a comma-separated list: never (the default) for no retries; always for every query that did not succeed; generic when the reason of the failure contains GENERIC\_INTERNAL\_ERROR; exhausted when the query exhausted the resources at this scale factor; retryable for both generic and exhausted. never, always and retryable cannot be combined with another value. Used only when maxAttempts is above 1 and waitTimeout above 0. The CamelAwsAthenaRetry header takes precedence over this option.

Enum values:

-   never
    
-   always
    
-   retryable
    
-   exhausted
    
-   generic
    





 | never | String |
| **uriEndpointOverride** (producer) | The URI that the client sends its requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useMessageBodyForSql** (producer) | Whether to use the message body as the SQL query to run. When enabled, a non-empty message body takes precedence over the CamelAwsAthenaQueryString header and the queryString option. When disabled, the message body is not used as the query. | false | boolean |
| **waitTimeout** (producer) | The maximum time in milliseconds that startQueryExecution waits for the query to complete, checking its state after initialDelay and then every delay. 0, the default, does not wait: the producer returns after starting the query, without its state, and makes no retries. A query that fails, or still runs when the time is up, does not fail the exchange: check the CamelAwsAthenaQueryExecutionState header. A negative value fails the exchange. The CamelAwsAthenaWaitTimeout header takes precedence over this option. | 0 | long |
| **workGroup** (producer) | The name of the workgroup that startQueryExecution runs the query in, and whose query executions listQueryExecutions lists. If not set, Athena uses the primary workgroup. The CamelAwsAthenaWorkGroup header takes precedence over this option. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonAthenaClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.athena.AthenaClient. When this option is set or autowired, the endpoint does not build a client of its own, so the credentials, region, proxy and endpoint override options are not used. The endpoint does not close a client that is set or autowired. |  | AthenaClient |
| **clientRequestToken** (advanced) | The idempotency token of startQueryExecution, a unique case-sensitive string of 32 to 128 characters. If not set, the AWS SDK generates a new token for each request. For a token it has seen before, Athena starts no new query and returns the same query execution ID, or fails if the query string differs. The token is sent unchanged on the first attempt; on retries, a deterministic UUID derived from the token and the attempt number is used so each retry is treated as a new query while remaining within the length limit. The CamelAwsAthenaClientRequestToken header takes precedence over this option. |  | String |
| **includeTrace** (advanced) | Whether startQueryExecution adds an SQL comment line (starting with --) before the query, with the URI of the from endpoint, the exchange ID and the route ID as JSON, to trace the query back to the exchange. The CamelAwsAthenaIncludeTrace header takes precedence over this option. | false | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the client sends its requests through. The proxy is used only when proxyPort is set as well. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the client sends its requests through. The proxy is used only when proxyHost is set as well. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the client uses to connect to the proxy. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials. The client uses it with secretKey as static credentials, or with secretKey and sessionToken when useSessionCredentials is true. |  | String |
| **encryptionOption** (security) | 

The encryption of the query results that startQueryExecution stores in S3: SSE\_S3, SSE\_KMS or CSE\_KMS. If not set, no encryption configuration is sent with the query. If the workgroup enforces its own configuration, Athena uses the encryption of the workgroup. The CamelAwsAthenaEncryptionOption header takes precedence over this option.

Enum values:

-   SSE\_S3
    
-   SSE\_KMS
    
-   CSE\_KMS
    
-   null
    





 |  | EncryptionOption |
| **kmsKey** (security) | The ARN or ID of the KMS key for the SSE\_KMS and CSE\_KMS encryption options. It requires an encryption option: startQueryExecution fails if kmsKey is set without one. The CamelAwsAthenaKmsKey header takes precedence over this option. |  | String |
| **profileCredentialsName** (security) | The name of the profile that the client loads when useProfileCredentialsProvider is true. If not set, the AWS SDK uses the profile that the AWS\_PROFILE environment variable or the aws.profile system property names, or else the profile named default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, which the client uses together with accessKey. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. The client uses it only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the client trusts all TLS certificates without validating them. It applies to every connection of the client, not only when the endpoint is overridden. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the web identity token, the profile files, and the container and instance metadata. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the client loads the credentials from a profile of the AWS config and credentials files, the one that profileCredentialsName names. It takes precedence over useSessionCredentials, accessKey and secretKey, but not over useDefaultCredentialsProvider. | false | boolean |
| **useSessionCredentials** (security) | Whether the client uses temporary session credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-athena.`

All 40 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The component configuration. |  | Athena2Configuration |
| **database** (producer) | The name of the database that startQueryExecution runs the query in, sent as the database of the query execution context. If not set, no database is sent. The CamelAwsAthenaDatabase header takes precedence over this option. |  | String |
| **delay** (producer) | The time in milliseconds between two checks of the state of the query, after the first one. Used only when waitTimeout is above 0. The CamelAwsAthenaDelay header takes precedence over this option. | 2000 | long |
| **initialDelay** (producer) | The time in milliseconds before startQueryExecution checks the state of the query for the first time; the checks after a retry wait delay instead. Used only when waitTimeout is above 0. The CamelAwsAthenaInitialDelay header takes precedence over this option. | 1000 | long |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxAttempts** (producer) | The maximum number of times that startQueryExecution starts the query; 1, the default, makes no retries. The query is started again only when it completed without success and the failure matches the retry option, which requires waitTimeout above 0. A query still running when waitTimeout is up is not started again. A value below 1 fails the exchange. The CamelAwsAthenaMaxAttempts header takes precedence over this option. | 1 | int |
| **maxResults** (producer) | The maximum number of results that one request returns: rows for getQueryResults (1 to 1000), query execution IDs for listQueryExecutions (0 to 50). With outputType StreamList, it is the size of each page. If not set, Athena uses its own default. The CamelAwsAthenaMaxResults header takes precedence over this option. |  | Integer |
| **nextToken** (producer) | The token of the page of results to read, which is the NextToken of an earlier response of getQueryResults or listQueryExecutions. If not set, the first page is read. The CamelAwsAthenaNextToken header takes precedence over this option. |  | String |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsAthenaOperation header takes precedence over this option.

Enum values:

-   getQueryExecution
    
-   getQueryResults
    
-   listQueryExecutions
    
-   startQueryExecution
    





 | startQueryExecution | Athena2Operations |
| **outputLocation** (producer) | The location in Amazon S3 where startQueryExecution stores the query results, such as s3://path/to/query/bucket/, ending with a forward slash. If neither this option nor the CamelAwsAthenaOutputLocation header (which takes precedence) is set, Athena uses the workgroup’s output location when the workgroup enforces its own configuration, or fails with an InvalidRequestException if the workgroup has no location configured. |  | String |
| **outputType** (producer) | 

How getQueryResults returns the results. StreamList, the default, returns a GetQueryResultsIterable that pages through all results, calling Athena as it is read. SelectList returns one page as a GetQueryResultsResponse, at most 1000 rows, and sets the CamelAwsAthenaNextToken header to the token of the next page. S3Pointer returns the S3 location of the results file as text. The CamelAwsAthenaOutputType header takes precedence over this option.

Enum values:

-   StreamList
    
-   SelectList
    
-   S3Pointer
    





 | StreamList | Athena2OutputType |
| **overrideEndpoint** (producer) | Whether the client sends its requests to the URI of uriEndpointOverride instead of the endpoint of the AWS region. Without uriEndpointOverride this option has no effect. | false | boolean |
| **queryExecutionId** (producer) | The ID of the query execution that getQueryExecution and getQueryResults read. The CamelAwsAthenaQueryExecutionId header, which startQueryExecution sets, takes precedence over this option. These operations fail if neither is set. |  | String |
| **queryString** (producer) | The SQL query to run. The CamelAwsAthenaQueryString header takes precedence over this option, and when useMessageBodyForSql is enabled, so does a non-empty message body. Except for simple queries, prefer setting the query in the header to avoid having to deal with URL encoding issues. |  | String |
| **region** (producer) | 

The AWS region of Athena, as a lowercase region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, such as the aws.region system property or the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **resetWaitTimeoutOnRetry** (producer) | Whether waitTimeout starts again with each attempt of the query. If true, each attempt waits up to waitTimeout, so the total wait can reach waitTimeout times maxAttempts. If false, waitTimeout is the limit for all attempts together, counted from the first start. The CamelAwsAthenaResetWaitTimeoutOnRetry header takes precedence over this option. | true | boolean |
| **retry** (producer) | 

Which failures of a completed query make startQueryExecution start it again, as a comma-separated list: never (the default) for no retries; always for every query that did not succeed; generic when the reason of the failure contains GENERIC\_INTERNAL\_ERROR; exhausted when the query exhausted the resources at this scale factor; retryable for both generic and exhausted. never, always and retryable cannot be combined with another value. Used only when maxAttempts is above 1 and waitTimeout above 0. The CamelAwsAthenaRetry header takes precedence over this option.

Enum values:

-   never
    
-   always
    
-   retryable
    
-   exhausted
    
-   generic
    





 | never | String |
| **uriEndpointOverride** (producer) | The URI that the client sends its requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useMessageBodyForSql** (producer) | Whether to use the message body as the SQL query to run. When enabled, a non-empty message body takes precedence over the CamelAwsAthenaQueryString header and the queryString option. When disabled, the message body is not used as the query. | false | boolean |
| **waitTimeout** (producer) | The maximum time in milliseconds that startQueryExecution waits for the query to complete, checking its state after initialDelay and then every delay. 0, the default, does not wait: the producer returns after starting the query, without its state, and makes no retries. A query that fails, or still runs when the time is up, does not fail the exchange: check the CamelAwsAthenaQueryExecutionState header. A negative value fails the exchange. The CamelAwsAthenaWaitTimeout header takes precedence over this option. | 0 | long |
| **workGroup** (producer) | The name of the workgroup that startQueryExecution runs the query in, and whose query executions listQueryExecutions lists. If not set, Athena uses the primary workgroup. The CamelAwsAthenaWorkGroup header takes precedence over this option. |  | String |
| **amazonAthenaClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.athena.AthenaClient. When this option is set or autowired, the endpoint does not build a client of its own, so the credentials, region, proxy and endpoint override options are not used. The endpoint does not close a client that is set or autowired. |  | AthenaClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientRequestToken** (advanced) | The idempotency token of startQueryExecution, a unique case-sensitive string of 32 to 128 characters. If not set, the AWS SDK generates a new token for each request. For a token it has seen before, Athena starts no new query and returns the same query execution ID, or fails if the query string differs. The token is sent unchanged on the first attempt; on retries, a deterministic UUID derived from the token and the attempt number is used so each retry is treated as a new query while remaining within the length limit. The CamelAwsAthenaClientRequestToken header takes precedence over this option. |  | String |
| **includeTrace** (advanced) | Whether startQueryExecution adds an SQL comment line (starting with --) before the query, with the URI of the from endpoint, the exchange ID and the route ID as JSON, to trace the query back to the exchange. The CamelAwsAthenaIncludeTrace header takes precedence over this option. | false | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the client sends its requests through. The proxy is used only when proxyPort is set as well. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the client sends its requests through. The proxy is used only when proxyHost is set as well. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the client uses to connect to the proxy. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials. The client uses it with secretKey as static credentials, or with secretKey and sessionToken when useSessionCredentials is true. |  | String |
| **encryptionOption** (security) | 

The encryption of the query results that startQueryExecution stores in S3: SSE\_S3, SSE\_KMS or CSE\_KMS. If not set, no encryption configuration is sent with the query. If the workgroup enforces its own configuration, Athena uses the encryption of the workgroup. The CamelAwsAthenaEncryptionOption header takes precedence over this option.

Enum values:

-   SSE\_S3
    
-   SSE\_KMS
    
-   CSE\_KMS
    
-   null
    





 |  | EncryptionOption |
| **kmsKey** (security) | The ARN or ID of the KMS key for the SSE\_KMS and CSE\_KMS encryption options. It requires an encryption option: startQueryExecution fails if kmsKey is set without one. The CamelAwsAthenaKmsKey header takes precedence over this option. |  | String |
| **profileCredentialsName** (security) | The name of the profile that the client loads when useProfileCredentialsProvider is true. If not set, the AWS SDK uses the profile that the AWS\_PROFILE environment variable or the aws.profile system property names, or else the profile named default. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, which the client uses together with accessKey. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. The client uses it only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **trustAllCertificates** (security) | Whether the client trusts all TLS certificates without validating them. It applies to every connection of the client, not only when the endpoint is overridden. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the web identity token, the profile files, and the container and instance metadata. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the client loads the credentials from a profile of the AWS config and credentials files, the one that profileCredentialsName names. It takes precedence over useSessionCredentials, accessKey and secretKey, but not over useDefaultCredentialsProvider. | false | boolean |
| **useSessionCredentials** (security) | Whether the client uses temporary session credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. | false | boolean |

## Message Headers

The AWS Athena component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsAthenaOperation** (all) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#OPERATION) | 
The operation to perform: getQueryExecution, getQueryResults, listQueryExecutions or startQueryExecution. It takes precedence over the operation option.

Enum values:

-   getQueryExecution
    
-   getQueryResults
    
-   listQueryExecutions
    
-   startQueryExecution
    





 | startQueryExecution | Athena2Operations |
| **CamelAwsAthenaDatabase** (startQueryExecution) Constant: [`DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#DATABASE) | The name of the database that the query runs in. It takes precedence over the database option. |  | String |
| **CamelAwsAthenaQueryExecutionId** (getQueryExecution getQueryResults startQueryExecution) Constant: [`QUERY_EXECUTION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#QUERY_EXECUTION_ID) | The ID of the query execution. getQueryExecution and getQueryResults read the query execution with this ID, and it takes precedence over the queryExecutionId option. The three operations set it to the ID of the query execution. |  | String |
| **CamelAwsAthenaWorkGroup** (listQueryExecutions startQueryExecution) Constant: [`WORK_GROUP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#WORK_GROUP) | The name of the workgroup that startQueryExecution runs the query in, and whose query executions listQueryExecutions lists. It takes precedence over the workGroup option. |  | String |
| **CamelAwsAthenaNextToken** (getQueryResults listQueryExecutions) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#NEXT_TOKEN) | The token of the next page of results. getQueryResults with outputType SelectList and listQueryExecutions set it from the response, null on the last page, and read it to get that page. It takes precedence over the nextToken option. |  | String |
| **CamelAwsAthenaMaxResults** (getQueryResults listQueryExecutions) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#MAX_RESULTS) | The maximum number of results that one request returns: rows for getQueryResults (1 to 1000), query execution IDs for listQueryExecutions (0 to 50). It takes precedence over the maxResults option. |  | Integer |
| **CamelAwsAthenaIsTruncated** (getQueryResults listQueryExecutions) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#IS_TRUNCATED) | Whether more results are available: true when the response has a next token, which is then in the CamelAwsAthenaNextToken header. getQueryResults sets it only with outputType SelectList. |  | Boolean |
| **CamelAwsAthenaIncludeTrace** (startQueryExecution) Constant: [`INCLUDE_TRACE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#INCLUDE_TRACE) | Whether to add an SQL comment line (starting with --) before the query, with the URI of the from endpoint, the exchange ID and the route ID as JSON. It takes precedence over the includeTrace option. |  | boolean |
| **CamelAwsAthenaOutputLocation** (getQueryExecution getQueryResults startQueryExecution) Constant: [`OUTPUT_LOCATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#OUTPUT_LOCATION) | The location in Amazon S3 where startQueryExecution stores the query results, such as s3://path/to/query/bucket/, ending with a forward slash. It takes precedence over the outputLocation option. getQueryExecution, getQueryResults with outputType S3Pointer, and startQueryExecution set it to the S3 location of the results file of the query: null when the query has no result configuration, or when startQueryExecution does not wait for the query (waitTimeout 0). |  | String |
| **CamelAwsAthenaOutputType** (getQueryResults) Constant: [`OUTPUT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#OUTPUT_TYPE) | 

How getQueryResults returns the results: StreamList, SelectList or S3Pointer. It takes precedence over the outputType option.

Enum values:

-   StreamList
    
-   SelectList
    
-   S3Pointer
    





 |  | Athena2OutputType |
| **CamelAwsAthenaQueryExecutionState** (getQueryExecution getQueryResults startQueryExecution) Constant: [`QUERY_EXECUTION_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#QUERY_EXECUTION_STATE) | 

The state of the query execution, such as QUEUED, RUNNING, SUCCEEDED, FAILED or CANCELLED. getQueryExecution, getQueryResults with outputType S3Pointer, and startQueryExecution set it. startQueryExecution sets it to null when it does not wait for the query (waitTimeout 0).

Enum values:

-   QUEUED
    
-   RUNNING
    
-   SUCCEEDED
    
-   FAILED
    
-   CANCELLED
    
-   null
    





 |  | QueryExecutionState |
| **CamelAwsAthenaClientRequestToken** (startQueryExecution) Constant: [`CLIENT_REQUEST_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#CLIENT_REQUEST_TOKEN) | The idempotency token of the query, a unique case-sensitive string of 32 to 128 characters. For a token it has seen before, Athena starts no new query and returns the same query execution ID. Sent unchanged on the first attempt; on retries, a deterministic UUID derived from the token and the attempt number is used. It takes precedence over the clientRequestToken option. |  | String |
| **CamelAwsAthenaQueryString** (startQueryExecution) Constant: [`QUERY_STRING`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#QUERY_STRING) | The SQL query to run. It takes precedence over the queryString option. When the useMessageBodyForSql option is enabled, a non-empty message body takes precedence over this header. |  | String |
| **CamelAwsAthenaEncryptionOption** (startQueryExecution) Constant: [`ENCRYPTION_OPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#ENCRYPTION_OPTION) | 

The encryption of the query results in S3: SSE\_S3, SSE\_KMS or CSE\_KMS. It takes precedence over the encryptionOption option.

Enum values:

-   SSE\_S3
    
-   SSE\_KMS
    
-   CSE\_KMS
    
-   null
    





 |  | EncryptionOption |
| **CamelAwsAthenaKmsKey** (startQueryExecution) Constant: [`KMS_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#KMS_KEY) | The ARN or ID of the KMS key for the SSE\_KMS and CSE\_KMS encryption options. It takes precedence over the kmsKey option. |  | String |
| **CamelAwsAthenaWaitTimeout** (startQueryExecution) Constant: [`WAIT_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#WAIT_TIMEOUT) | The maximum time in milliseconds to wait for the query to complete; 0 does not wait. It takes precedence over the waitTimeout option. |  | long |
| **CamelAwsAthenaInitialDelay** (startQueryExecution) Constant: [`INITIAL_DELAY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#INITIAL_DELAY) | The time in milliseconds before the first check of the state of the query. It takes precedence over the initialDelay option. |  | long |
| **CamelAwsAthenaDelay** (startQueryExecution) Constant: [`DELAY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#DELAY) | The time in milliseconds between two checks of the state of the query. It takes precedence over the delay option. |  | long |
| **CamelAwsAthenaMaxAttempts** (startQueryExecution) Constant: [`MAX_ATTEMPTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#MAX_ATTEMPTS) | The maximum number of times to start the query; 1 makes no retries. It takes precedence over the maxAttempts option. |  | int |
| **CamelAwsAthenaRetry** (startQueryExecution) Constant: [`RETRY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#RETRY) | Which failures of a completed query start it again, as a comma-separated list of never, always, retryable, generic or exhausted. It takes precedence over the retry option. |  | String |
| **CamelAwsAthenaResetWaitTimeoutOnRetry** (startQueryExecution) Constant: [`RESET_WAIT_TIMEOUT_ON_RETRY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#RESET_WAIT_TIMEOUT_ON_RETRY) | Whether waitTimeout starts again with each attempt of the query. It takes precedence over the resetWaitTimeoutOnRetry option. |  | boolean |
| **CamelAwsAthenaStartQueryExecutionAttempts** (startQueryExecution) Constant: [`START_QUERY_EXECUTION_ATTEMPTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#START_QUERY_EXECUTION_ATTEMPTS) | The number of times that the query was started, above 1 when it was retried. |  | int |
| **CamelAwsAthenaStartQueryExecutionElapsedMillis** (startQueryExecution) Constant: [`START_QUERY_EXECUTION_ELAPSED_MILLIS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-athena/latest/org/apache/camel/component/aws2/athena/Athena2Constants.html#START_QUERY_EXECUTION_ELAPSED_MILLIS) | The time in milliseconds that startQueryExecution took, including the wait for the query to complete. |  | long |

## Message Body

The message body at each side of the AWS Athena component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The SQL of startQueryExecution, the default, as text: bytes, a stream or a file are read as text, a Map or a POJO is sent as its toString(). With no body the SQL comes from the CamelAwsAthenaQueryString header or the queryString option. The other operations do not use the body: they take the id of the query from the CamelAwsAthenaQueryExecutionId header, which startQueryExecution sets.

-   With `operation=startQueryExecution`: `text`, `bytes`, `stream`, `file` or `null`
    





 |
| **Producer output** | `pojo` | 

startQueryExecution, the default, leaves no body, with the id of the query in the CamelAwsAthenaQueryExecutionId header; with waitTimeout, the GetQueryExecutionResponse of the AWS SDK of the last check, whatever the state of the query. getQueryResults gives by outputType: for StreamList, the default, a GetQueryResultsIterable of the pages of rows, which calls Athena when it is read, such as by a split; for SelectList one page as a GetQueryResultsResponse; for S3Pointer the S3 location of the results as text. getQueryExecution and listQueryExecutions give the response of the AWS SDK.

-   With `operation=startQueryExecution`: `null` or `pojo`
    
-   With `operation=getQueryResults`: `iterator`, `pojo` or `text`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).