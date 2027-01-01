# AWS RedshiftData

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run SQL in Amazon Redshift, the data warehouse of AWS. Camel uses the Redshift Data API, so you need no JDBC driver and no open connection.

> **Tip**
> For many small statements, or to read rows as maps, use [SQL](sql-component.md) with the JDBC driver of Redshift. This component fits for a few statements that may take long, and from places that cannot connect to the cluster, such as a Lambda function.

-   **Category**: Cloud, Serverless, Database, Big Data
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-redshift.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-redshift</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-redshift-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-redshift` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (31) | [Message Body](#_generated_body)

## Example

This route counts the orders, waits for the result, and reads it:

**Java**

```java
from("direct:count")
    .setHeader("CamelAwsRedshiftDataWorkGroupName", constant("shop-wg"))
    .setHeader("CamelAwsRedshiftDataDatabase", constant("dev"))
    .setHeader("CamelAwsRedshiftDataSqlStatement",
        constant("SELECT count(*) FROM orders"))
    .setHeader("CamelAwsRedshiftDataWaitTimeSeconds", constant("30"))
    .to("aws2-redshift-data:shop?operation=executeStatement")
    .setHeader("CamelAwsRedshiftDataStatementId", simple("${body.id}"))
    .to("aws2-redshift-data:shop?operation=getStatementResult")
    .log("${body.records}");
```

**XML**

```xml
<route>
  <from uri="direct:count"/>
  <setHeader name="CamelAwsRedshiftDataWorkGroupName">
    <constant>shop-wg</constant>
  </setHeader>
  <setHeader name="CamelAwsRedshiftDataDatabase">
    <constant>dev</constant>
  </setHeader>
  <setHeader name="CamelAwsRedshiftDataSqlStatement">
    <constant>SELECT count(*) FROM orders</constant>
  </setHeader>
  <setHeader name="CamelAwsRedshiftDataWaitTimeSeconds">
    <constant>30</constant>
  </setHeader>
  <to uri="aws2-redshift-data:shop?operation=executeStatement"/>
  <setHeader name="CamelAwsRedshiftDataStatementId">
    <simple>${body.id}</simple>
  </setHeader>
  <to uri="aws2-redshift-data:shop?operation=getStatementResult"/>
  <log message="${body.records}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:count
      steps:
        - setHeader:
            name: CamelAwsRedshiftDataWorkGroupName
            expression:
              constant:
                expression: shop-wg
        - setHeader:
            name: CamelAwsRedshiftDataDatabase
            expression:
              constant:
                expression: dev
        - setHeader:
            name: CamelAwsRedshiftDataSqlStatement
            expression:
              constant:
                expression: SELECT count(*) FROM orders
        - setHeader:
            name: CamelAwsRedshiftDataWaitTimeSeconds
            expression:
              constant:
                expression: "30"
        - to:
            uri: aws2-redshift-data:shop
            parameters:
              operation: executeStatement
        - setHeader:
            name: CamelAwsRedshiftDataStatementId
            expression:
              simple:
                expression: "${body.id}"
        - to:
            uri: aws2-redshift-data:shop
            parameters:
              operation: getStatementResult
        - log:
            message: "${body.records}"
```

Redshift runs a statement in the background, so you need two steps:

1.  `executeStatement` starts it. The body is the answer of AWS, with the ID of the statement. With `CamelAwsRedshiftDataWaitTimeSeconds`, Redshift waits up to that time before it answers. Without it, the answer comes at once.
    
2.  `getStatementResult` reads the rows, with the ID from the first step. It fails when the statement is not done yet.
    

The word `shop` after the colon is only a label.

## Check a Long Statement

> **Warning**
> A statement with an error in it does **not** fail the step `executeStatement`. You see the error when you ask for the state, or when you read the result.

For a statement that takes long, such as a `COPY` or an `UPDATE`, ask for its state until it is done:

**Java**

```java
from("direct:load")
    .setHeader("CamelAwsRedshiftDataStatementId", simple("${body.id}"))
    .loopDoWhile(simple(
        "${body.statusAsString} !in 'FINISHED,FAILED,ABORTED'"))
        .delay(5000).end()
        .to("aws2-redshift-data:shop?operation=describeStatement")
    .end()
    .log("The statement is ${body.statusAsString}");
```

**XML**

```xml
<route>
  <from uri="direct:load"/>
  <setHeader name="CamelAwsRedshiftDataStatementId">
    <simple>${body.id}</simple>
  </setHeader>
  <loop doWhile="true">
    <simple>${body.statusAsString} !in 'FINISHED,FAILED,ABORTED'</simple>
    <delay>
      <constant>5000</constant>
    </delay>
    <to uri="aws2-redshift-data:shop?operation=describeStatement"/>
  </loop>
  <log message="The statement is ${body.statusAsString}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:load
      steps:
        - setHeader:
            name: CamelAwsRedshiftDataStatementId
            expression:
              simple:
                expression: "${body.id}"
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${body.statusAsString} !in 'FINISHED,FAILED,ABORTED'"
            steps:
              - delay:
                  expression:
                    constant:
                      expression: 5000
              - to:
                  uri: aws2-redshift-data:shop
                  parameters:
                    operation: describeStatement
        - log:
            message: "The statement is ${body.statusAsString}"
```

The status is `FINISHED`, `FAILED` or `ABORTED` at the end. After `describeStatement`, the text of the error is in `${body.error}`.

To not ask at all, set the header `CamelAwsRedshiftDataWithEvent` to `true`. Redshift then sends an event to [AWS EventBridge](aws2-eventbridge-component.md) when the statement is done.

## Which Database and User

Each message says where to run the statement. The names of the headers start with `CamelAwsRedshiftData`, which is left out here:

 
| Your database | Headers |
| --- | --- |
| Redshift Serverless | `WorkGroupName`, `Database` |
| A cluster, with a user of the database | `ClusterIdentifier`, `Database`, `DbUser` |
| With a user and password from AWS Secrets Manager | `SecretArn`, `Database`, and the workgroup or the cluster |

The operations that ask about a statement, such as `getStatementResult`, need only its ID.

## Values in the SQL

> **Caution**
> Do not put text from outside into the SQL. Somebody could send SQL instead of a value. Use parameters.

Write `:name` in the SQL, and give the values in a header. They are objects of the AWS library, so this needs Java:

_Java-only: the parameters are objects of the AWS library_

```java
from("direct:ordersOfShop")
    .setHeader("CamelAwsRedshiftDataWorkGroupName", constant("shop-wg"))
    .setHeader("CamelAwsRedshiftDataDatabase", constant("dev"))
    .setHeader("CamelAwsRedshiftDataSqlStatement",
        constant("SELECT id, total FROM orders WHERE shop = :shop"))
    .process(e -> e.getMessage().setHeader("CamelAwsRedshiftDataSqlParameterList",
        List.of(SqlParameter.builder()
            .name("shop")
            .value(e.getMessage().getHeader("shop", String.class))
            .build())))
    .to("aws2-redshift-data:shop?operation=executeStatement");
```

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-redshift-data.use-default-credentials-provider = true
camel.component.aws2-redshift-data.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `redshift-data:ExecuteStatement` and `redshift-data:GetStatementResult`. Without a secret, it also needs `redshift-serverless:GetCredentials`, or `redshift:GetClusterCredentials` for a cluster.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsRedshiftDataOperation`. The names of all headers start with `CamelAwsRedshiftData`, which is left out here. All operations except the four that take a `StatementId` or list statements also need the headers of [Which Database and User](#_which_database_and_user).

The body is always the answer of AWS, as an object of its library.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| **Statements** |
| `executeStatement` | Starts one statement | `SqlStatement`, `SqlParameterList`, `StatementName`, `WaitTimeSeconds`, `WithEvent`, `ResultFormat`, `ClientToken` |
| `batchExecuteStatement` | Starts up to 40 statements, one after the other. When one fails, all are undone | `SqlStatementList`, `SqlParameterList`, `StatementName`, `WaitTimeSeconds`, `WithEvent`, `ExecutionMode` |
| `describeStatement` | Shows the state of a statement | `StatementId` |
| `getStatementResult` | Reads the rows of a statement | `StatementId`, `NextToken`, `WaitTimeSeconds` |
| `cancelStatement` | Stops a statement | `StatementId` |
| `listStatements` | Lists the latest statements. Without `Status`, only the finished ones | `Status`, `StatementName`, `RoleLevel`, `StatementsMaxResults`, `NextToken` |
| **Databases and tables** |
| `listDatabases` | Lists the databases | `DatabasesMaxResults`, `NextToken` |
| `listSchemas` | Lists the schemas | `SchemaPattern`, `SchemasMaxResults`, `NextToken` |
| `listTables` | Lists the tables | `SchemaPattern`, `TablePattern`, `TablesMaxResults`, `NextToken` |
| `describeTable` | Lists the columns of a table | `Schema`, `Table`, `DescribeTableMaxResults`, `NextToken` |

Long lists and results come in pages. `${body.nextToken}` has the token of the next page. Put it into the header `CamelAwsRedshiftDataNextToken`, and call the operation again.

Statements do not share a session, so a temporary table is gone in the next one. Set `CamelAwsRedshiftDataSessionKeepAliveSeconds` to keep the session open, and send `${body.sessionId}` in the header `CamelAwsRedshiftDataSessionId` with the next statement.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:tables")
    .setBody(constant(ListTablesRequest.builder()
        .workgroupName("shop-wg")
        .database("dev")
        .schemaPattern("public")
        .build()))
    .to("aws2-redshift-data:shop?operation=listTables&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS RedshiftData endpoint is configured using URI syntax:

```
aws2-redshift-data:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | A logical name of the endpoint, which you choose freely. The producer does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsRedshiftDataOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listDatabases
    
-   listSchemas
    
-   listStatements
    
-   listTables
    
-   describeTable
    
-   executeStatement
    
-   batchExecuteStatement
    
-   cancelStatement
    
-   describeStatement
    
-   getStatementResult
    





 |  | RedshiftData2Operations |
| **overrideEndpoint** (producer) | Whether the client sends its requests to the URI of uriEndpointOverride instead of the endpoint of the AWS region. Without uriEndpointOverride this option has no effect. | false | boolean |
| **pojoRequest** (producer) | Whether the message body is the request of the AWS SDK for the operation, such as an ExecuteStatementRequest for executeStatement, which the producer sends as it is. If true, the headers are not used and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile that the client loads when useProfileCredentialsProvider is true. If not set, the AWS SDK uses the profile that the AWS\_PROFILE environment variable or the aws.profile system property names, or else the profile named default. |  | String |
| **region** (producer) | 

The AWS region of the Redshift Data API, as a lowercase region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, such as the aws.region system property or the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client trusts all TLS certificates without validating them. It applies to every connection of the client, also when the endpoint is not overridden. | false | boolean |
| **uriEndpointOverride** (producer) | The URI that the client sends its requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether the client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the profile files, and the container and instance metadata. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether the client loads the credentials from a profile of the AWS config and credentials files, the one that profileCredentialsName names. It takes precedence over useSessionCredentials, accessKey and secretKey, but not over useDefaultCredentialsProvider. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **awsRedshiftDataClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.redshiftdata.RedshiftDataClient. When this option is set or autowired, the endpoint does not build a client of its own, so the credentials, region, proxy and endpoint override options are not used. The endpoint does not close a client that is set or autowired. |  | RedshiftDataClient |
| **proxyHost** (proxy) | The host name of the proxy that the client sends its requests through. The proxy is used only when proxyPort is set as well. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the client sends its requests through. The proxy is used only when proxyHost is set as well. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the client uses to connect to the proxy. It is used only when proxyHost and proxyPort are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials. The client uses it with secretKey as static credentials, or with secretKey and sessionToken when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, which the client uses together with accessKey. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. The client uses it only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **useSessionCredentials** (security) | Whether the client uses temporary session credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-redshift-data.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the component copies to each endpoint that it creates, so that the endpoints share its values. |  | RedshiftData2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsRedshiftDataOperation header replaces this option. If neither is set, the exchange fails.

Enum values:

-   listDatabases
    
-   listSchemas
    
-   listStatements
    
-   listTables
    
-   describeTable
    
-   executeStatement
    
-   batchExecuteStatement
    
-   cancelStatement
    
-   describeStatement
    
-   getStatementResult
    





 |  | RedshiftData2Operations |
| **overrideEndpoint** (producer) | Whether the client sends its requests to the URI of uriEndpointOverride instead of the endpoint of the AWS region. Without uriEndpointOverride this option has no effect. | false | boolean |
| **pojoRequest** (producer) | Whether the message body is the request of the AWS SDK for the operation, such as an ExecuteStatementRequest for executeStatement, which the producer sends as it is. If true, the headers are not used and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile that the client loads when useProfileCredentialsProvider is true. If not set, the AWS SDK uses the profile that the AWS\_PROFILE environment variable or the aws.profile system property names, or else the profile named default. |  | String |
| **region** (producer) | 

The AWS region of the Redshift Data API, as a lowercase region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, such as the aws.region system property or the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client trusts all TLS certificates without validating them. It applies to every connection of the client, also when the endpoint is not overridden. | false | boolean |
| **uriEndpointOverride** (producer) | The URI that the client sends its requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether the client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the profile files, and the container and instance metadata. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether the client loads the credentials from a profile of the AWS config and credentials files, the one that profileCredentialsName names. It takes precedence over useSessionCredentials, accessKey and secretKey, but not over useDefaultCredentialsProvider. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **awsRedshiftDataClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.redshiftdata.RedshiftDataClient. When this option is set or autowired, the endpoint does not build a client of its own, so the credentials, region, proxy and endpoint override options are not used. The endpoint does not close a client that is set or autowired. |  | RedshiftDataClient |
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
| **secretKey** (security) | The secret access key of the AWS credentials, which the client uses together with accessKey. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example from assuming an IAM role. The client uses it only when useSessionCredentials is true, together with accessKey and secretKey. |  | String |
| **useSessionCredentials** (security) | Whether the client uses temporary session credentials made of accessKey, secretKey and sessionToken, for example after assuming an IAM role. All three are required: if one of the three is missing, creating the client fails. | false | boolean |

## Message Headers

The AWS RedshiftData component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsRedshiftDataOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#OPERATION) | 
The operation to perform. It replaces the operation option.

Enum values:

-   listDatabases
    
-   listSchemas
    
-   listStatements
    
-   listTables
    
-   describeTable
    
-   executeStatement
    
-   batchExecuteStatement
    
-   cancelStatement
    
-   describeStatement
    
-   getStatementResult
    





 |  | RedshiftData2Operations |
| **CamelAwsRedshiftDataClusterIdentifier** (producer) Constant: [`CLUSTER_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#CLUSTER_IDENTIFIER) | The identifier of the provisioned cluster to connect to. Amazon Redshift requires it for a cluster with AWS Secrets Manager or temporary credentials. For listStatements it is a filter: only the statements that ran on this cluster are returned. Not used by cancelStatement, describeStatement and getStatementResult. |  | String |
| **CamelAwsRedshiftDataSecretArn** (producer) Constant: [`SECRET_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SECRET_ARN) | The name or ARN of the secret in AWS Secrets Manager that holds the user name and password of the database. Amazon Redshift requires it when it authenticates with AWS Secrets Manager. Not used by listStatements, cancelStatement, describeStatement and getStatementResult. |  | String |
| **CamelAwsRedshiftDataDatabase** (producer) Constant: [`DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#DATABASE) | The name of the database. For listSchemas, listTables and describeTable it is the database that holds the schemas or tables, and also the database to connect to when CamelAwsRedshiftDataConnectedDatabase is not set. For listStatements, together with CamelAwsRedshiftDataClusterIdentifier or CamelAwsRedshiftDataWorkGroupName, it is a filter: only the statements that ran in this database are returned. Not used by cancelStatement, describeStatement and getStatementResult. |  | String |
| **CamelAwsRedshiftDataWorkGroupName** (producer) Constant: [`WORKGROUP_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#WORKGROUP_NAME) | The name or ARN of the Amazon Redshift Serverless workgroup to connect to. Amazon Redshift requires it for a workgroup with AWS Secrets Manager or temporary credentials. For listStatements it is a filter: only the statements that ran in this workgroup are returned. Not used by cancelStatement, describeStatement and getStatementResult. |  | String |
| **CamelAwsRedshiftDataDatabasesMaxResults** (producer) Constant: [`LIST_DATABASES_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#LIST_DATABASES_MAX_RESULTS) | The maximum number of databases that listDatabases returns in one page. The response holds the nextToken of the next page, for CamelAwsRedshiftDataNextToken. |  | Integer |
| **CamelAwsRedshiftDataDbUser** (producer) Constant: [`DB_USER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#DB_USER) | The database user name. Amazon Redshift requires it to connect to a cluster as a database user with temporary credentials. Not used by listStatements, cancelStatement, describeStatement and getStatementResult. |  | String |
| **CamelAwsRedshiftDataConnectedDatabase** (producer) Constant: [`CONNECTED_DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#CONNECTED_DATABASE) | The database to connect to with the credentials, when it is not the database in CamelAwsRedshiftDataDatabase. Used by listSchemas, listTables and describeTable. |  | String |
| **CamelAwsRedshiftDataSchemaPattern** (producer) Constant: [`SCHEMA_PATTERN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SCHEMA_PATTERN) | A pattern of schema names for listSchemas and listTables, in which % matches any number of characters and \_ matches one character. If not set, all schemas match. |  | String |
| **CamelAwsRedshiftDataSchemasMaxResults** (producer) Constant: [`LIST_SCHEMAS_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#LIST_SCHEMAS_MAX_RESULTS) | The maximum number of schemas that listSchemas returns in one page. The response holds the nextToken of the next page, for CamelAwsRedshiftDataNextToken. |  | Integer |
| **CamelAwsRedshiftDataStatementsMaxResults** (producer) Constant: [`LIST_STATEMENTS_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#LIST_STATEMENTS_MAX_RESULTS) | The maximum number of SQL statements that listStatements returns in one page, at most 100. The response holds the nextToken of the next page, for CamelAwsRedshiftDataNextToken. |  | Integer |
| **CamelAwsRedshiftDataStatementName** (producer) Constant: [`STATEMENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#STATEMENT_NAME) | The name of the SQL statement. executeStatement and batchExecuteStatement give the statement this name, and listStatements returns the statements whose name starts with this value, which is case-sensitive. |  | String |
| **CamelAwsRedshiftDataStatus** (producer) Constant: [`STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#STATUS) | The status of the statements that listStatements returns: SUBMITTED, PICKED, STARTED, FINISHED, ABORTED, FAILED or ALL. If not set, Amazon Redshift returns only the finished statements. |  | String |
| **CamelAwsRedshiftDataRoleLevel** (producer) Constant: [`ROLE_LEVEL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#ROLE_LEVEL) | Whether listStatements returns all statements that the IAM role of the caller ran (true), or only those of the current IAM session (false). If not set, Amazon Redshift uses true. |  | Boolean |
| **CamelAwsRedshiftDataTablesMaxResults** (producer) Constant: [`LIST_TABLES_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#LIST_TABLES_MAX_RESULTS) | The maximum number of tables that listTables returns in one page, at most 1000. The response holds the nextToken of the next page, for CamelAwsRedshiftDataNextToken. |  | Integer |
| **CamelAwsRedshiftDataTablePattern** (producer) Constant: [`TABLE_PATTERN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#TABLE_PATTERN) | A pattern of table names for listTables, in which % matches any number of characters and \_ matches one character. If not set, all tables match. |  | String |
| **CamelAwsRedshiftDataTable** (producer) Constant: [`TABLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#TABLE) | The name of the table that describeTable describes. If not set, describeTable describes all tables of the matching schemas. |  | String |
| **CamelAwsRedshiftDataSchema** (producer) Constant: [`SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SCHEMA) | The schema of the table that describeTable describes. If not set, the tables of all schemas match. |  | String |
| **CamelAwsRedshiftDataDescribeTableMaxResults** (producer) Constant: [`DESCRIBE_TABLE_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#DESCRIBE_TABLE_MAX_RESULTS) | The maximum number of columns that describeTable returns in one page, at most 1000. The response holds the nextToken of the next page, for CamelAwsRedshiftDataNextToken. |  | Integer |
| **CamelAwsRedshiftDataStatementId** (producer) Constant: [`STATEMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#STATEMENT_ID) | The ID of the SQL statement for cancelStatement, describeStatement and getStatementResult, as the response of executeStatement or batchExecuteStatement returns it. For the result of one statement of a batch, add its number as a suffix, for example :2 for the second. |  | String |
| **CamelAwsRedshiftDataWithEvent** (producer) Constant: [`WITH_EVENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#WITH_EVENT) | Whether Amazon Redshift sends an event to the Amazon EventBridge event bus after the SQL statements run. Used by executeStatement and batchExecuteStatement. |  | Boolean |
| **CamelAwsRedshiftDataClientToken** (producer) Constant: [`CLIENT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#CLIENT_TOKEN) | A unique, case-sensitive identifier of at most 64 characters, which makes a retried request idempotent. Used by executeStatement and batchExecuteStatement. |  | String |
| **CamelAwsRedshiftDataSqlStatement** (producer) Constant: [`SQL_STATEMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SQL_STATEMENT) | The SQL statement that executeStatement runs, which must be a single statement. Unless CamelAwsRedshiftDataWaitTimeSeconds is set, the producer does not wait for the statement to finish: describeStatement and getStatementResult take the ID that the response returns. |  | String |
| **CamelAwsRedshiftDataSqlParameterList** (producer) Constant: [`SQL_PARAMETER_LIST`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SQL_PARAMETER_LIST) | The parameters of the SQL statements of executeStatement and batchExecuteStatement, as a java.util.List of software.amazon.awssdk.services.redshiftdata.model.SqlParameter, each with a name and a value. A statement refers to a parameter as :name. |  | List |
| **CamelAwsRedshiftDataSqlStatementList** (producer) Constant: [`SQL_STATEMENT_LIST`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SQL_STATEMENT_LIST) | The SQL statements that batchExecuteStatement runs, as a java.util.List of String with at most 40 statements. They run one after the other in a single transaction, which is rolled back if one of them fails, unless CamelAwsRedshiftDataExecutionMode is AUTO\_COMMIT. |  | List |
| **CamelAwsRedshiftDataNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#NEXT_TOKEN) | The token of the page of results to return, from the nextToken of the response of the previous call. Used by listDatabases, listSchemas, listStatements, listTables, describeTable and getStatementResult. |  | String |
| **CamelAwsRedshiftDataWaitTimeSeconds** (producer) Constant: [`WAIT_TIME_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#WAIT_TIME_SECONDS) | The number of seconds that executeStatement, batchExecuteStatement and getStatementResult wait for the statement to finish before they return. |  | Integer |
| **CamelAwsRedshiftDataExecutionMode** (producer) Constant: [`EXECUTION_MODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#EXECUTION_MODE) | How batchExecuteStatement runs the statements: in one transaction (TRANSACTION) or each statement committed on its own (AUTO\_COMMIT). |  | String |
| **CamelAwsRedshiftDataResultFormat** (producer) Constant: [`RESULT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#RESULT_FORMAT) | The format of the result of executeStatement and batchExecuteStatement: JSON (the default) or CSV. The getStatementResult operation reads JSON results only: a CSV result can only be read with GetStatementResultV2 of the AWS API, which this component does not offer. |  | String |
| **CamelAwsRedshiftDataSessionId** (producer) Constant: [`SESSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SESSION_ID) | The ID of the session that executeStatement and batchExecuteStatement run in, as a previous response with CamelAwsRedshiftDataSessionKeepAliveSeconds returns it. |  | String |
| **CamelAwsRedshiftDataSessionKeepAliveSeconds** (producer) Constant: [`SESSION_KEEP_ALIVE_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-redshift/latest/org/apache/camel/component/aws2/redshift/data/RedshiftData2Constants.html#SESSION_KEEP_ALIVE_SECONDS) | The number of seconds that the session of executeStatement and batchExecuteStatement stays open after the statement ends, so that a later statement can run in it. |  | Integer |

## Message Body

The message body at each side of the AWS RedshiftData component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the SQL of executeStatement in CamelAwsRedshiftDataSqlStatement; SQL in the body is not run. With pojoRequest=true the request of the AWS SDK for the operation, such as an ExecuteStatementRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the ExecuteStatementResponse of executeStatement, which does not wait for the statement, or the GetStatementResultResponse of getStatementResult with one page of records. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).