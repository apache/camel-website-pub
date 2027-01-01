# AWS Timestream

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This aws2-timestream is deprecated and may be removed in a future release.

Write measured values with a time, such as from sensors, to Amazon Timestream for LiveAnalytics, and ask for them with SQL.

> **Warning**
> This component is deprecated since Camel 4.25. AWS has closed this service to new customers since June 20, 2025. Existing customers can still use it. For a new application, AWS recommends Amazon Timestream for InfluxDB. See the [guide of AWS](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html).

-   **Category**: Cloud, Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, deprecated, since Camel 4.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-timestream.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-timestream</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-timestream-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-timestream` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (24) | [Message Headers](#_generated_headers) (40) | [Message Body](#_generated_body)

## Example

This route asks for the average temperature of each room in the last hour:

**Java**

```java
from("direct:temperatures")
    .setHeader("CamelAwsTimestreamQueryString",
        constant("SELECT room, avg(measure_value::double)"
            + " FROM home.sensors WHERE time > ago(1h) GROUP BY room"))
    .to("aws2-timestream:query:home?operation=query&queryAllPages=true")
    .log("${body.rows}");
```

**XML**

```xml
<route>
  <from uri="direct:temperatures"/>
  <setHeader name="CamelAwsTimestreamQueryString">
    <constant>SELECT room, avg(measure_value::double) FROM home.sensors WHERE time &gt; ago(1h) GROUP BY room</constant>
  </setHeader>
  <to uri="aws2-timestream:query:home?operation=query&amp;queryAllPages=true"/>
  <log message="${body.rows}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:temperatures
      steps:
        - setHeader:
            name: CamelAwsTimestreamQueryString
            expression:
              constant:
                expression: "SELECT room, avg(measure_value::double) FROM home.sensors WHERE time > ago(1h) GROUP BY room"
        - to:
            uri: aws2-timestream:query:home
            parameters:
              operation: query
              queryAllPages: true
        - log:
            message: "${body.rows}"
```

The word after the first colon says what you do: `query` to ask, or `write` to write and to manage tables. The word `home` after it is only a label.

## Write Values

The values are objects of the AWS library, so this needs Java:

_Java-only: the records are objects of the AWS library_

```java
from("direct:measure")
    .setHeader("CamelAwsTimestreamDatabaseName", constant("home"))
    .setHeader("CamelAwsTimestreamTableName", constant("sensors"))
    .process(e -> e.getMessage().setHeader("CamelAwsTimestreamRecordList",
        List.of(Record.builder()
            .dimensions(d -> d.name("room").value("kitchen"))
            .measureName("temperature")
            .measureValue(e.getMessage().getBody(String.class))
            .measureValueType(MeasureValueType.DOUBLE)
            .time(String.valueOf(System.currentTimeMillis()))
            .build())))
    .to("aws2-timestream:write:home?operation=writeRecords");
```

One request can have up to 100 records. When they have something in common, such as the room or the time, put it once into the header `CamelAwsTimestreamRecord`. This header alone writes nothing.

## Large Results

AWS gives the rows in pages. With `queryAllPages=true`, Camel reads all pages and puts the rows together. Use it only when they fit into the memory.

Without it, the body is one page. When there is a next page, the header `CamelAwsTimestreamQueryNextToken` has its token, so send the same query again. Look at this header, and not at the number of rows: a page can be empty while the query still runs. Set the size of a page with `CamelAwsTimestreamQueryMaxRows`.

The operations that list something work the same way, with the headers `CamelAwsTimestreamMaxResults` and `CamelAwsTimestreamNextToken`.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-timestream.use-default-credentials-provider = true
camel.component.aws2-timestream.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights of each operation that you use, such as `timestream:Select` and `timestream:WriteRecords`.

It also needs `timestream:DescribeEndpoints`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsTimestreamOperation`. It must fit to the client type in the URI, `write` or `query`. The names of all headers start with `CamelAwsTimestream`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| **With aws2-timestream:write** |
| `writeRecords` | Writes values | `DatabaseName`, `TableName`, `RecordList`, `Record` |
| `createDatabase`, `updateDatabase` | Creates or changes a database | `DatabaseName`, `KmsKeyId` |
| `describeDatabase`, `deleteDatabase` | Shows or deletes a database | `DatabaseName` |
| `listDatabases` | Lists the databases | `MaxResults`, `NextToken` |
| `createTable`, `updateTable` | Creates or changes a table | `DatabaseName`, `TableName`, `RetentionProperties`, `TableSchema` |
| `describeTable`, `deleteTable` | Shows or deletes a table | `DatabaseName`, `TableName` |
| `listTables` | Lists the tables | `DatabaseName`, `MaxResults`, `NextToken` |
| `createBatchLoadTask` | Loads files from S3 | `TargetDatabaseName`, `TargetTableName`, `DataSourceConfiguration`, `ReportConfiguration` |
| `describeBatchLoadTask`, `resumeBatchLoadTask` | Shows a load, or goes on with it | `TaskId` |
| `listBatchLoadTasks` | Lists the loads | `TaskStatus`, `MaxResults`, `NextToken` |
| **With aws2-timestream:query** |
| `query` | Runs a query | `QueryString`, `QueryMaxRows`, `QueryNextToken` |
| `prepareQuery` | Checks a query | `QueryString`, `QueryValidateOnly` |
| `cancelQuery` | Stops a query | `QueryId` |
| `createScheduledQuery` | Runs a query again and again, and writes the result to a table | `ScheduledQueryName`, `QueryString`, `ScheduleExpression`, `ScheduledQueryExecutionRoleArn`, `NotificationTopicArn`, `ErrorReportS3BucketName` |
| `describeScheduledQuery`, `deleteScheduledQuery` | Shows or deletes one | `ScheduledQueryArn` |
| `updateScheduledQuery` | Turns one on or off | `ScheduledQueryArn`, `ScheduledQueryState` |
| `executeScheduledQuery` | Runs one now | `ScheduledQueryArn`, `ScheduledQueryInvocationTime` |
| `listScheduledQueries` | Lists them | `MaxResults`, `NextToken` |

`describeEndpoints` works with both.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:createTable")
    .setBody(constant(CreateTableRequest.builder()
        .databaseName("home")
        .tableName("sensors")
        .retentionProperties(r -> r
            .memoryStoreRetentionPeriodInHours(24L)
            .magneticStoreRetentionPeriodInDays(365L))
        .build()))
    .to("aws2-timestream:write:home?operation=createTable&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Timestream endpoint is configured using URI syntax:

```
aws2-timestream:clientType:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientType** (producer) | 
**Required** The type of the client: write for the databases, tables, batch load tasks and records of the Write API of Amazon Timestream for LiveAnalytics, or query for the queries and scheduled queries of its Query API. describeEndpoints is an operation of both.

Enum values:

-   write
    
-   query
    





 |  | Timestream2ClientType |
| **label** (producer) | A logical name of the endpoint, which you choose freely. The producer does not use it: the database, table or query to act on is given in headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs, which must be one of the clientType of the endpoint: the query and scheduled query operations for query, the others for write, and describeEndpoints for both. The CamelAwsTimestreamOperation header replaces this option.

Enum values:

-   describeEndpoints
    
-   createBatchLoadTask
    
-   describeBatchLoadTask
    
-   resumeBatchLoadTask
    
-   listBatchLoadTasks
    
-   createDatabase
    
-   deleteDatabase
    
-   describeDatabase
    
-   updateDatabase
    
-   listDatabases
    
-   createTable
    
-   deleteTable
    
-   describeTable
    
-   updateTable
    
-   listTables
    
-   writeRecords
    
-   createScheduledQuery
    
-   deleteScheduledQuery
    
-   executeScheduledQuery
    
-   updateScheduledQuery
    
-   describeScheduledQuery
    
-   listScheduledQueries
    
-   prepareQuery
    
-   query
    
-   cancelQuery
    





 |  | Timestream2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a WriteRecordsRequest or a QueryRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **queryAllPages** (producer) | For the query operation: read all the pages of the result, and give all the rows in one QueryResponse. Without it, the body is one page, and the CamelAwsTimestreamQueryNextToken header gives the token of the next page. Not used with pojoRequest. | false | boolean |
| **region** (producer) | 

The AWS region of Timestream, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client of Timestream trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **awsTimestreamQueryClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.timestreamquery.TimestreamQueryClient for an endpoint of the query clientType; a write endpoint does not use it. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | TimestreamQueryClient |
| **awsTimestreamWriteClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.timestreamwrite.TimestreamWriteClient for an endpoint of the write clientType; a query endpoint does not use it. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | TimestreamWriteClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Timestream connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Timestream connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Timestream uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless the client option of the clientType (awsTimestreamWriteClient or awsTimestreamQueryClient) is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless the client option of the clientType (awsTimestreamWriteClient or awsTimestreamQueryClient) is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. All three are required: if one of the three is missing, creating the client fails. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-timestream.`

All 24 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | Timestream2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs, which must be one of the clientType of the endpoint: the query and scheduled query operations for query, the others for write, and describeEndpoints for both. The CamelAwsTimestreamOperation header replaces this option.

Enum values:

-   describeEndpoints
    
-   createBatchLoadTask
    
-   describeBatchLoadTask
    
-   resumeBatchLoadTask
    
-   listBatchLoadTasks
    
-   createDatabase
    
-   deleteDatabase
    
-   describeDatabase
    
-   updateDatabase
    
-   listDatabases
    
-   createTable
    
-   deleteTable
    
-   describeTable
    
-   updateTable
    
-   listTables
    
-   writeRecords
    
-   createScheduledQuery
    
-   deleteScheduledQuery
    
-   executeScheduledQuery
    
-   updateScheduledQuery
    
-   describeScheduledQuery
    
-   listScheduledQueries
    
-   prepareQuery
    
-   query
    
-   cancelQuery
    





 |  | Timestream2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a WriteRecordsRequest or a QueryRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **queryAllPages** (producer) | For the query operation: read all the pages of the result, and give all the rows in one QueryResponse. Without it, the body is one page, and the CamelAwsTimestreamQueryNextToken header gives the token of the next page. Not used with pojoRequest. | false | boolean |
| **region** (producer) | 

The AWS region of Timestream, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client of Timestream trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **awsTimestreamQueryClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.timestreamquery.TimestreamQueryClient for an endpoint of the query clientType; a write endpoint does not use it. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | TimestreamQueryClient |
| **awsTimestreamWriteClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.timestreamwrite.TimestreamWriteClient for an endpoint of the write clientType; a query endpoint does not use it. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | TimestreamWriteClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Timestream connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Timestream connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Timestream uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless the client option of the clientType (awsTimestreamWriteClient or awsTimestreamQueryClient) is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless the client option of the clientType (awsTimestreamWriteClient or awsTimestreamQueryClient) is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. All three are required: if one of the three is missing, creating the client fails. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Timestream component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsTimestreamOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#OPERATION) | 
The operation that the producer performs, as text or as a Timestream2Operations. It replaces the operation option.

Enum values:

-   describeEndpoints
    
-   createBatchLoadTask
    
-   describeBatchLoadTask
    
-   resumeBatchLoadTask
    
-   listBatchLoadTasks
    
-   createDatabase
    
-   deleteDatabase
    
-   describeDatabase
    
-   updateDatabase
    
-   listDatabases
    
-   createTable
    
-   deleteTable
    
-   describeTable
    
-   updateTable
    
-   listTables
    
-   writeRecords
    
-   createScheduledQuery
    
-   deleteScheduledQuery
    
-   executeScheduledQuery
    
-   updateScheduledQuery
    
-   describeScheduledQuery
    
-   listScheduledQueries
    
-   prepareQuery
    
-   query
    
-   cancelQuery
    





 |  | Timestream2Operations |
| **CamelAwsTimestreamRecord** (producer) Constant: [`RECORD`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#RECORD) | The common attributes of the writeRecords operation: the dimensions, measure and time values that all the records of the CamelAwsTimestreamRecordList header share. It is not written as a record of its own. |  | Record |
| **CamelAwsTimestreamRecordList** (producer) Constant: [`RECORD_LIST`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#RECORD_LIST) | The records that writeRecords writes, as a List of the Record of the AWS SDK. Timestream accepts at most 100 records in one request. |  | List |
| **CamelAwsTimestreamTaskStatus** (producer) Constant: [`TASK_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TASK_STATUS) | The status of the batch load tasks that listBatchLoadTasks lists, such as IN\_PROGRESS or SUCCEEDED, as text. If not set, the tasks of every status are listed. |  | String |
| **CamelAwsTimestreamTaskId** (producer) Constant: [`TASK_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TASK_ID) | The ID of the batch load task, for describeBatchLoadTask and resumeBatchLoadTask. |  | String |
| **CamelAwsTimestreamDatabaseName** (producer) Constant: [`DATABASE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#DATABASE_NAME) | The name of the database, for the database operations except listDatabases, the table operations and writeRecords. For createScheduledQuery, the database of the table that the scheduled query writes its results to. |  | String |
| **CamelAwsTimestreamTableName** (producer) Constant: [`TABLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TABLE_NAME) | The name of the table, for createTable, deleteTable, describeTable, updateTable and writeRecords. For createScheduledQuery, the table that the scheduled query writes its results to. |  | String |
| **CamelAwsTimestreamTargetDatabaseName** (producer) Constant: [`TARGET_DATABASE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TARGET_DATABASE_NAME) | The name of the database that the batch load task of createBatchLoadTask loads the data into. |  | String |
| **CamelAwsTimestreamTargetTableName** (producer) Constant: [`TARGET_TABLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TARGET_TABLE_NAME) | The name of the table that the batch load task of createBatchLoadTask loads the data into. |  | String |
| **CamelAwsTimestreamRecordVersion** (producer) Constant: [`RECORD_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#RECORD_VERSION) | The version that createBatchLoadTask gives to the records it loads. A record with a higher version replaces the measure value of an existing record of the same time series and time. |  | Long |
| **CamelAwsTimestreamDataModelConfiguration** (producer) Constant: [`DATA_MODEL_CONFIGURATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#DATA_MODEL_CONFIGURATION) | The data model of the batch load task of createBatchLoadTask, which maps the columns of the source data to the dimensions, measures and time of the records, as a DataModelConfiguration of the AWS SDK. |  | DataModelConfiguration |
| **CamelAwsTimestreamDataSourceConfiguration** (producer) Constant: [`DATA_SOURCE_CONFIGURATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#DATA_SOURCE_CONFIGURATION) | The source data of the batch load task of createBatchLoadTask: its S3 location and its format, as a DataSourceConfiguration of the AWS SDK. |  | DataSourceConfiguration |
| **CamelAwsTimestreamReportConfiguration** (producer) Constant: [`REPORT_CONFIGURATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#REPORT_CONFIGURATION) | The S3 location where the batch load task of createBatchLoadTask writes its error report, as a ReportConfiguration of the AWS SDK. |  | ReportConfiguration |
| **CamelAwsTimestreamTableSchema** (producer) Constant: [`SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEMA) | The schema of the table for createTable and updateTable, which defines its composite partition key, as a Schema of the AWS SDK. |  | Schema |
| **CamelAwsTimestreamRetentionProperties** (producer) Constant: [`RETENTION_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#RETENTION_PROPERTIES) | How long the memory store and the magnetic store of the table keep the data, for createTable and updateTable, as a RetentionProperties of the AWS SDK. |  | RetentionProperties |
| **CamelAwsTimestreamMagneticStoreWriteProperties** (producer) Constant: [`MAGNETIC_STORE_WRITE_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#MAGNETIC_STORE_WRITE_PROPERTIES) | Whether the table accepts writes of records that are older than the retention of its memory store, and where Timestream reports the rejected records, for createTable and updateTable, as a MagneticStoreWriteProperties of the AWS SDK. |  | MagneticStoreWriteProperties |
| **CamelAwsTimestreamTimeColumn** (producer) Constant: [`TIME_COLUMN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#TIME_COLUMN) | The column of the query result that gives the time of the records that the scheduled query of createScheduledQuery writes. |  | String |
| **CamelAwsTimestreamMeasureColumnName** (producer) Constant: [`MEASURE_NAME_COLUMN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#MEASURE_NAME_COLUMN) | The column of the query result that gives the measure name of the records that the scheduled query of createScheduledQuery writes. |  | String |
| **CamelAwsTimestreamDimensionMappingList** (producer) Constant: [`DIMENSION_MAPPING_LIST`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#DIMENSION_MAPPING_LIST) | The columns of the query result that are the dimensions of the records that the scheduled query of createScheduledQuery writes, as a List of the DimensionMapping of the AWS SDK. |  | List |
| **CamelAwsTimestreamMultiMeasureMappings** (producer) Constant: [`MULTI_MEASURE_MAPPINGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#MULTI_MEASURE_MAPPINGS) | How the scheduled query of createScheduledQuery maps the columns of the query result to multi-measure records, as a MultiMeasureMappings of the AWS SDK. Use it or the CamelAwsTimestreamMixedMeasureMappingList header. |  | MultiMeasureMappings |
| **CamelAwsTimestreamMixedMeasureMappingList** (producer) Constant: [`MIXED_MEASURE_MAPPING_LIST`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#MIXED_MEASURE_MAPPING_LIST) | How the scheduled query of createScheduledQuery maps the measures of the query result to records, as a List of the MixedMeasureMapping of the AWS SDK. Use it or the CamelAwsTimestreamMultiMeasureMappings header. |  | List |
| **CamelAwsTimestreamScheduledQueryName** (producer) Constant: [`SCHEDULED_QUERY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULED_QUERY_NAME) | The name of the scheduled query that createScheduledQuery creates. |  | String |
| **CamelAwsTimestreamScheduledQueryArn** (producer) Constant: [`SCHEDULED_QUERY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULED_QUERY_ARN) | The Amazon Resource Name (ARN) of the scheduled query, for deleteScheduledQuery, executeScheduledQuery, updateScheduledQuery and describeScheduledQuery. |  | String |
| **CamelAwsTimestreamScheduledQueryState** (producer) Constant: [`SCHEDULED_QUERY_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULED_QUERY_STATE) | The state that updateScheduledQuery sets on the scheduled query: ENABLED or DISABLED, as text. |  | String |
| **CamelAwsTimestreamScheduledQueryInvocationTime** (producer) Constant: [`SCHEDULED_QUERY_INVOCATION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULED_QUERY_INVOCATION_TIME) | The time of the run that executeScheduledQuery starts: Timestream runs the query as if it was invoked at this time. |  | Instant |
| **CamelAwsTimestreamQueryString** (producer) Constant: [`QUERY_STRING`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#QUERY_STRING) | The SQL query, for query and prepareQuery, or the query that the scheduled query of createScheduledQuery runs. |  | String |
| **CamelAwsTimestreamQueryId** (producer) Constant: [`QUERY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#QUERY_ID) | The ID of the query that cancelQuery cancels, as given in the QueryResponse of query. |  | String |
| **CamelAwsTimestreamQueryValidateOnly** (producer) Constant: [`QUERY_VALIDATE_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#QUERY_VALIDATE_ONLY) | Whether prepareQuery only validates the query string, without storing the prepared query for later use. |  | Boolean |
| **CamelAwsTimestreamQueryMaxRows** (producer) Constant: [`QUERY_MAX_ROWS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#QUERY_MAX_ROWS) | The maximum number of rows in one page of the result of query. If not set, Timestream returns as many rows as fit in a page of 1 MB. |  | Integer |
| **CamelAwsTimestreamQueryNextToken** (producer) Constant: [`QUERY_NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#QUERY_NEXT_TOKEN) | The token of a page of a query result. As input, the query operation reads the page of this token; as output, it is the token of the next page, and it is removed after the last page. Set the same query string to read the next page. |  | String |
| **CamelAwsTimestreamMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#MAX_RESULTS) | The maximum number of items that listBatchLoadTasks, listDatabases, listTables and listScheduledQueries return. The response holds one page only, and the CamelAwsTimestreamNextToken header gives the token of the next page when there are more. |  | Integer |
| **CamelAwsTimestreamNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#NEXT_TOKEN) | The token of a page of the result of listBatchLoadTasks, listDatabases, listTables and listScheduledQueries. As input, the operation reads the page of this token; as output, it is the token of the next page, and it is removed after the last page. Set the same other headers to read the next page. |  | String |
| **CamelAwsTimestreamScheduleExpression** (producer) Constant: [`SCHEDULE_EXPRESSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULE_EXPRESSION) | The schedule of the scheduled query that createScheduledQuery creates, as a cron or rate expression, for example rate(1 hour). |  | String |
| **CamelAwsTimestreamNotificationTopicArn** (producer) Constant: [`NOTIFICATION_TOPIC_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#NOTIFICATION_TOPIC_ARN) | The Amazon Resource Name (ARN) of the Amazon SNS topic that receives the notifications of the scheduled query that createScheduledQuery creates. |  | String |
| **CamelAwsTimestreamErrorReportS3BucketName** (producer) Constant: [`ERROR_REPORT_S3_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#ERROR_REPORT_S3_BUCKET_NAME) | The name of the S3 bucket that the scheduled query of createScheduledQuery writes its error reports to. The other CamelAwsTimestreamErrorReportS3 headers are used only when it is set. |  | String |
| **CamelAwsTimestreamErrorReportS3ObjectKeyPrefix** (producer) Constant: [`ERROR_REPORT_S3_OBJECT_KEY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#ERROR_REPORT_S3_OBJECT_KEY_PREFIX) | The prefix of the object keys of the error reports of the scheduled query of createScheduledQuery. Used only with the CamelAwsTimestreamErrorReportS3BucketName header. |  | String |
| **CamelAwsTimestreamErrorReportS3EncryptionOption** (producer) Constant: [`ERROR_REPORT_S3_ENCRYPTION_OPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#ERROR_REPORT_S3_ENCRYPTION_OPTION) | How S3 encrypts the error reports of the scheduled query of createScheduledQuery: SSE\_S3 or SSE\_KMS, as text. Used only with the CamelAwsTimestreamErrorReportS3BucketName header. |  | String |
| **CamelAwsTimestreamScheduledQueryExecutionRoleArn** (producer) Constant: [`SCHEDULED_QUERY_EXECUTION_ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#SCHEDULED_QUERY_EXECUTION_ROLE_ARN) | The Amazon Resource Name (ARN) of the IAM role that Timestream assumes to run the scheduled query that createScheduledQuery creates. |  | String |
| **CamelAwsTimestreamClientToken** (producer) Constant: [`CLIENT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#CLIENT_TOKEN) | A token that makes createBatchLoadTask, createScheduledQuery and executeScheduledQuery idempotent: a repeated request with the same token has the same result. If not set, the AWS SDK generates one for each request. |  | String |
| **CamelAwsTimestreamKmsKeyId** (producer) Constant: [`KMS_KEY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-timestream/latest/org/apache/camel/component/aws2/timestream/Timestream2Constants.html#KMS_KEY_ID) | The AWS KMS key that encrypts at rest the database of createDatabase and updateDatabase, or the scheduled query of createScheduledQuery. |  | String |

## Message Body

The message body at each side of the AWS Timestream component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations of both client types take their input from headers, such as the records of writeRecords in CamelAwsTimestreamRecordList, a List of the Record of the AWS SDK, and the SQL of query in CamelAwsTimestreamQueryString. With pojoRequest=true the request of the AWS SDK for the operation, such as a WriteRecordsRequest or a QueryRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the WriteRecordsResponse of writeRecords, or the QueryResponse of query with one page of rows: the CamelAwsTimestreamQueryNextToken header gives the next page, and queryAllPages=true gives the rows of all the pages. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).