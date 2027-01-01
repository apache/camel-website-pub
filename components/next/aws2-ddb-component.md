# AWS DynamoDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write items to a table in Amazon DynamoDB, and read, change and delete them.

-   **Category**: Cloud, Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-ddb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-ddb.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws dynamodb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-ddb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-ddb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-ddb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-ddb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (25) | [Component Options](#_generated_component) (28) | [Message Headers](#_generated_headers) (51) | [Message Body](#_generated_body)

## Example

This route stores each JSON file of a folder as an item in the table `orders`:

**Java**

```java
from("file:orders")
    .transformDataType("aws2-ddb:application-json")
    .to("aws2-ddb:orders");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <transformDataType toType="aws2-ddb:application-json"/>
  <to uri="aws2-ddb:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - transformDataType:
            toType: aws2-ddb:application-json
        - to:
            uri: aws2-ddb:orders
```

DynamoDB wants a type for each value. The transformer `aws2-ddb:application-json` takes care of this. It turns your JSON, such as `{"id": "1001", "customer": "Anna", "total": 25}`, into the headers that the component needs. An item with the same key is replaced.

This route reads the item with a key:

**Java**

```java
from("direct:find")
    .setBody(simple("{\"id\": \"${header.id}\"}"))
    .transformDataType("aws2-ddb:application-json")
    .to("aws2-ddb:orders?operation=GetItem")
    .log("${header.CamelAwsDdbAttributes[customer].s}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setBody>
    <simple>{"id": "${header.id}"}</simple>
  </setBody>
  <transformDataType toType="aws2-ddb:application-json"/>
  <to uri="aws2-ddb:orders?operation=GetItem"/>
  <log message="${header.CamelAwsDdbAttributes[customer].s}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"id": "${header.id}"}'
        - transformDataType:
            toType: aws2-ddb:application-json
        - to:
            uri: aws2-ddb:orders
            parameters:
              operation: GetItem
        - log:
            message: "${header.CamelAwsDdbAttributes[customer].s}"
```

The body of your message stays as it is. The result is in the header `CamelAwsDdbAttributes`, as a map of `AttributeValue` objects of the AWS library. Get a text with `.s`, a number with `.n`, and yes or no with `.bool`. When there is no such item, the map is empty, and this `log` fails. To check it first, use `${header.CamelAwsDdbAttributes.size} > 0`, such as in a [Filter](eips/filter-eip.md).

The table must exist, or see [Create the Table](#_create_the_table).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-ddb.use-default-credentials-provider = true
camel.component.aws2-ddb.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `dynamodb:DescribeTable` when the route starts, and the one of the operation, such as `dynamodb:PutItem`.

## Change and Delete Items

To change some attributes of an item, and keep the others, put the key and the new values into the JSON:

**Java**

```java
from("direct:paid")
    .setBody(simple("{\"key\": {\"id\": \"${header.id}\"}, \"item\": {\"paid\": true}}"))
    .transformDataType("aws2-ddb:application-json")
    .to("aws2-ddb:orders?operation=UpdateItem");
```

**XML**

```xml
<route>
  <from uri="direct:paid"/>
  <setBody>
    <simple>{"key": {"id": "${header.id}"}, "item": {"paid": true}}</simple>
  </setBody>
  <transformDataType toType="aws2-ddb:application-json"/>
  <to uri="aws2-ddb:orders?operation=UpdateItem"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:paid
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"key": {"id": "${header.id}"}, "item": {"paid": true}}'
        - transformDataType:
            toType: aws2-ddb:application-json
        - to:
            uri: aws2-ddb:orders
            parameters:
              operation: UpdateItem
```

To delete an item, give only its key:

**Java**

```java
from("direct:remove")
    .setBody(simple("{\"id\": \"${header.id}\"}"))
    .transformDataType("aws2-ddb:application-json")
    .to("aws2-ddb:orders?operation=DeleteItem");
```

**XML**

```xml
<route>
  <from uri="direct:remove"/>
  <setBody>
    <simple>{"id": "${header.id}"}</simple>
  </setBody>
  <transformDataType toType="aws2-ddb:application-json"/>
  <to uri="aws2-ddb:orders?operation=DeleteItem"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remove
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"id": "${header.id}"}'
        - transformDataType:
            toType: aws2-ddb:application-json
        - to:
            uri: aws2-ddb:orders
            parameters:
              operation: DeleteItem
```

To get the item as it was before, set the header `CamelAwsDdbReturnValues` to `ALL_OLD`. It is then in the header `CamelAwsDdbAttributes`. For `UpdateItem`, `ALL_NEW` gives the item after the change.

> **Important**
> When a route calls DynamoDB more than once, remove the headers in between, with [Remove Headers](eips/removeHeaders-eip.md) and the pattern `CamelAwsDdb*`. Otherwise, the transformer finds the item of the first call, and does not look at the new body.

### From JSON to DynamoDB

 
| JSON | DynamoDB type |
| --- | --- |
| A text, number, yes or no, `null` | `S`, `N`, `BOOL`, `NULL` |
| An object | A map, `M` |
| An array of texts or of numbers that are all different | A set, `SS` or `NS`. **A set has no order** |
| Any other array, also an empty one | A list, `L` |

So the same field can be a set in one item and a list in another, as `["a", "b"]` is a set, and `["a", "a"]` is a list. Keep this in mind when other programs read the table.

The body can be a text, bytes, a file, a stream or a Jackson `JsonNode`. For a Java object, use `marshal().json()` first. When you set the operation with the header `CamelAwsDdbOperation` and not with the option, the transformer knows only `PutItem`, `UpdateItem` and `DeleteItem`.

## Read Many Items

`Query` reads all items with the same partition key, of the table or of an index. `Scan` reads the whole table, which costs more with each item. This route finds the orders of a customer, with an index that has `customer` as its key:

_Java-only: the condition is an object of the AWS library_

```java
from("direct:ordersOfCustomer")
    .process(e -> e.getMessage().setHeader("CamelAwsDdbKeyConditions",
        Map.of("customer", Condition.builder()
            .comparisonOperator(ComparisonOperator.EQ)
            .attributeValueList(AttributeValue.fromS(
                e.getMessage().getHeader("customer", String.class)))
            .build())))
    .setHeader("CamelAwsDdbIndexName", constant("by-customer"))
    .to("aws2-ddb:orders?operation=Query")
    .split(header("CamelAwsDdbItems"))
        .log("${body[id].s}: ${body?[total].n}")
    .end();
```

The items are in the header `CamelAwsDdbItems`. More headers say what to read:

 
| Header | What it does |
| --- | --- |
| `CamelAwsDdbFilterExpression` | Returns only some of the items, such as `total > :min`. The value of `:min` is in the map `CamelAwsDdbFilterExpressionAttributeValues`. You still pay for all items that were read |
| `CamelAwsDdbProjectExpression` | Returns only these attributes, such as `id, total` |
| `CamelAwsDdbScanIndexForward` | With `false`, `Query` gives the last items first |
| `CamelAwsDdbLimit` | How many items to read at most |

**DynamoDB stops after 1 MB.** Then the header `CamelAwsDdbIsTruncated` is `true`. To get the next page, copy `CamelAwsDdbLastEvaluatedKey` to `CamelAwsDdbStartKey`, and call it again, such as in a [Loop](eips/loop-eip.md).

A read may not see a change that was made a moment ago. To always get the newest values, set `consistentRead=true`. It costs twice as much.

## Use SQL

DynamoDB also knows a kind of SQL, with the name _PartiQL_:

_Java-only: the parameters are objects of the AWS library_

```java
from("direct:sql")
    .setHeader("CamelAwsDdbStatement",
        constant("SELECT id, total FROM \"orders\" WHERE customer = ?"))
    .process(e -> e.getMessage().setHeader("CamelAwsDdbStatementParameters",
        List.of(AttributeValue.fromS(
            e.getMessage().getHeader("customer", String.class)))))
    .to("aws2-ddb:orders?operation=ExecuteStatement")
    .log("${header.CamelAwsDdbExecuteStatementItems}");
```

A `WHERE` without the key of the table reads the whole table, as a `Scan` does.

> **Warning**
> Always use `?` and the parameters for values that come from a message. When you put them into the text of the statement, a sender can change what the statement does.

When there are more items, the header `CamelAwsDdbNextToken` is set. With the header still there, the next call reads the next page. So remove it before you run another statement.

## All Operations

  
| Operation | It reads the header | It sets the header |
| --- | --- | --- |
| `PutItem` | `CamelAwsDdbItem` | `CamelAwsDdbAttributes` |
| `GetItem`, `DeleteItem` | `CamelAwsDdbKey` | `CamelAwsDdbAttributes` |
| `UpdateItem` | `CamelAwsDdbKey`, `CamelAwsDdbUpdateValues` | `CamelAwsDdbAttributes` |
| `Query` | `CamelAwsDdbKeyConditions` | `CamelAwsDdbItems`, `CamelAwsDdbCount` |
| `Scan` |  | `CamelAwsDdbItems`, `CamelAwsDdbCount` |
| `BatchGetItems` | `CamelAwsDdbBatchItems` | `CamelAwsDdbBatchResponse`, and `CamelAwsDdbUnprocessedKeys` with what was not read |
| `BatchWriteItems` | `CamelAwsDdbBatchWriteItems` | `CamelAwsDdbBatchWriteUnprocessedItems` with what was not written |
| `TransactWriteItems` | `CamelAwsDdbTransactWriteItems` |  |
| `TransactGetItems` | `CamelAwsDdbTransactGetItems` | `CamelAwsDdbTransactGetResponse` |
| `ExecuteStatement` | `CamelAwsDdbStatement`, `CamelAwsDdbStatementParameters` | `CamelAwsDdbExecuteStatementItems` |
| `BatchExecuteStatement` | `CamelAwsDdbBatchStatements` | `CamelAwsDdbBatchStatementResponse` |
| `DescribeTable`, `DeleteTable` |  | `CamelAwsDdbTableStatus`, `CamelAwsDdbTableItemCount` and others |
| `UpdateTable` | `CamelAwsDdbReadCapacity`, `CamelAwsDdbWriteCapacity` | The same as `DescribeTable` |

**The batch operations do not fail when DynamoDB leaves something out**, such as because you write too fast. So check the header with the unprocessed items, and send them again.

This route writes two items together. Either both are stored, or none:

_Java-only: the items are objects of the AWS library_

```java
from("direct:transaction")
    .process(e -> e.getMessage().setHeader("CamelAwsDdbTransactWriteItems",
        List.of(
            put("1001", "Anna"),
            put("1002", "Bob"))))
    .to("aws2-ddb:orders?operation=TransactWriteItems");
```

It uses this method of the same class:

```java
static TransactWriteItem put(String id, String customer) {
    return TransactWriteItem.builder().put(p -> p
        .tableName("orders")
        .item(Map.of(
            "id", AttributeValue.fromS(id),
            "customer", AttributeValue.fromS(customer)))).build();
}
```

The batch, transaction and SQL operations name the table in the request. All others use the one of the endpoint, or the header `CamelAwsDdbTableName`.

After `DescribeTable`, remove the headers `CamelAwsDdbReadCapacity` and `CamelAwsDdbWriteCapacity` before an `UpdateTable` in the same route. Otherwise, it takes the old numbers from there, and not the ones of your options.

## Create the Table

When the route starts, Camel looks whether the table exists. If not, it creates it, when you say how:

```text
aws2-ddb:orders?keyAttributeName=id&keyAttributeType=HASH&keyScalarType=S&readCapacity=5&writeCapacity=5
```

The table then has one key, a text with the name `id`. Without these options, the route does not start when the table is missing. This is good for a test. In production, create your tables with the tool that you use for the rest of AWS.

To start without this check, set `enabledInitialDescribeTable=false`. You need this when your user does not have the right `dynamodb:DescribeTable`.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws dynamodb --background
```

Tell Camel to use it:

```properties
camel.component.aws2-ddb.access-key = accesskey
camel.component.aws2-ddb.secret-key = secretkey
camel.component.aws2-ddb.region = us-east-1
camel.component.aws2-ddb.override-endpoint = true
camel.component.aws2-ddb.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS DynamoDB endpoint is configured using URI syntax:

```
aws2-ddb:tableName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **tableName** (producer) | **Required** The name of the DynamoDB table that the operations work on. The CamelAwsDdbTableName header replaces it for a message. The endpoint checks, and if needed creates, this table when it starts (see enabledInitialDescribeTable). The batch, transaction and PartiQL operations name their tables in their own headers and do not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **consistentRead** (producer) | Whether GetItem, Query, Scan and ExecuteStatement use strongly consistent reads (ConsistentRead) instead of the eventually consistent reads that DynamoDB uses by default. A strongly consistent read uses twice the read capacity, and DynamoDB rejects it on a global secondary index. The CamelAwsDdbConsistentRead header replaces this option. | false | boolean |
| **enabledInitialDescribeTable** (producer) | Whether the endpoint calls DescribeTable on its table when it starts, and waits until the table is ACTIVE, for at most 5 minutes. If the table does not exist, the endpoint creates it with the keyAttributeName, keyAttributeType, keyScalarType, readCapacity and writeCapacity options, and waits until it is ACTIVE. If false, the endpoint starts without calling DynamoDB. | true | boolean |
| **keyAttributeName** (producer) | The name of the key attribute of the table that the endpoint creates when it starts, if the table does not exist (see enabledInitialDescribeTable). It is not used for a table that exists. |  | String |
| **keyAttributeType** (producer) | The key type (KeyType) of the key attribute of the table that the endpoint creates when it starts: HASH for a partition key. This attribute is the only key of the table, so it must be HASH. It is not used for a table that exists. |  | String |
| **keyScalarType** (producer) | The data type (ScalarAttributeType) of the key attribute of the table that the endpoint creates when it starts: S for String, N for Number or B for Binary. It is not used for a table that exists. |  | String |
| **operation** (producer) | 
The operation to perform. The CamelAwsDdbOperation header replaces it for a message.

Enum values:

-   BatchGetItems
    
-   BatchWriteItems
    
-   BatchExecuteStatement
    
-   DeleteItem
    
-   DeleteTable
    
-   DescribeTable
    
-   ExecuteStatement
    
-   GetItem
    
-   PutItem
    
-   Query
    
-   Scan
    
-   TransactGetItems
    
-   TransactWriteItems
    
-   UpdateItem
    
-   UpdateTable
    





 | PutItem | Ddb2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **readCapacity** (producer) | The read capacity units (ReadCapacityUnits) of the provisioned throughput: of the table that the endpoint creates when it starts, and of the UpdateTable operation, where the CamelAwsDdbReadCapacity header replaces it. DynamoDB rejects both requests when the read or the write capacity is missing. |  | Long |
| **region** (producer) | 

The AWS region of Amazon DynamoDB, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **writeCapacity** (producer) | The write capacity units (WriteCapacityUnits) of the provisioned throughput: of the table that the endpoint creates when it starts, and of the UpdateTable operation, where the CamelAwsDdbWriteCapacity header replaces it. DynamoDB rejects both requests when the read or the write capacity is missing. |  | Long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonDDBClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.dynamodb.DynamoDbClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | DynamoDbClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon DynamoDB connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon DynamoDB connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon DynamoDB uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonDDBClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonDDBClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon DynamoDB trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-ddb.`

All 28 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The component configuration. |  | Ddb2Configuration |
| **consistentRead** (producer) | Whether GetItem, Query, Scan and ExecuteStatement use strongly consistent reads (ConsistentRead) instead of the eventually consistent reads that DynamoDB uses by default. A strongly consistent read uses twice the read capacity, and DynamoDB rejects it on a global secondary index. The CamelAwsDdbConsistentRead header replaces this option. | false | boolean |
| **enabledInitialDescribeTable** (producer) | Whether the endpoint calls DescribeTable on its table when it starts, and waits until the table is ACTIVE, for at most 5 minutes. If the table does not exist, the endpoint creates it with the keyAttributeName, keyAttributeType, keyScalarType, readCapacity and writeCapacity options, and waits until it is ACTIVE. If false, the endpoint starts without calling DynamoDB. | true | boolean |
| **keyAttributeName** (producer) | The name of the key attribute of the table that the endpoint creates when it starts, if the table does not exist (see enabledInitialDescribeTable). It is not used for a table that exists. |  | String |
| **keyAttributeType** (producer) | The key type (KeyType) of the key attribute of the table that the endpoint creates when it starts: HASH for a partition key. This attribute is the only key of the table, so it must be HASH. It is not used for a table that exists. |  | String |
| **keyScalarType** (producer) | The data type (ScalarAttributeType) of the key attribute of the table that the endpoint creates when it starts: S for String, N for Number or B for Binary. It is not used for a table that exists. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation to perform. The CamelAwsDdbOperation header replaces it for a message.

Enum values:

-   BatchGetItems
    
-   BatchWriteItems
    
-   BatchExecuteStatement
    
-   DeleteItem
    
-   DeleteTable
    
-   DescribeTable
    
-   ExecuteStatement
    
-   GetItem
    
-   PutItem
    
-   Query
    
-   Scan
    
-   TransactGetItems
    
-   TransactWriteItems
    
-   UpdateItem
    
-   UpdateTable
    





 | PutItem | Ddb2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **readCapacity** (producer) | The read capacity units (ReadCapacityUnits) of the provisioned throughput: of the table that the endpoint creates when it starts, and of the UpdateTable operation, where the CamelAwsDdbReadCapacity header replaces it. DynamoDB rejects both requests when the read or the write capacity is missing. |  | Long |
| **region** (producer) | 

The AWS region of Amazon DynamoDB, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **writeCapacity** (producer) | The write capacity units (WriteCapacityUnits) of the provisioned throughput: of the table that the endpoint creates when it starts, and of the UpdateTable operation, where the CamelAwsDdbWriteCapacity header replaces it. DynamoDB rejects both requests when the read or the write capacity is missing. |  | Long |
| **amazonDDBClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.dynamodb.DynamoDbClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | DynamoDbClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon DynamoDB connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon DynamoDB connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon DynamoDB uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonDDBClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonDDBClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon DynamoDB trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS DynamoDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsDdbAttributes** (DeleteItem GetItem PutItem UpdateItem) Constant: [`ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#ATTRIBUTES) | The attributes that the operation returned, as a map of attribute name to AttributeValue. For GetItem, the attributes of the item, or an empty map when no item has the key. For PutItem, UpdateItem and DeleteItem, the attributes that CamelAwsDdbReturnValues asks for, or an empty map when that header is not set. |  | Map |
| **CamelAwsDdbAttributeNames** (producer) Constant: [`ATTRIBUTE_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#ATTRIBUTE_NAMES) | The names of the attributes that GetItem, Query and Scan read (the legacy AttributesToGet parameter). If not set, all attributes are read. DynamoDB rejects it in a request that also has an expression, such as CamelAwsDdbProjectExpression. |  | Collection |
| **CamelAwsDdbBatchItems** (producer) Constant: [`BATCH_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_ITEMS) | The items that BatchGetItems reads: a map of table name to the KeysAndAttributes with the primary keys of the items of that table. |  | Map |
| **CamelAwsDdbBatchResponse** (BatchGetItems) Constant: [`BATCH_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_RESPONSE) | The items that BatchGetItems read: a map of table name to the list of items of that table, each a map of attribute name to AttributeValue. |  | Map |
| **CamelAwsDdbConsistentRead** (producer) Constant: [`CONSISTENT_READ`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#CONSISTENT_READ) | Whether GetItem, Query, Scan and ExecuteStatement use a strongly consistent read (true) or an eventually consistent read (false). It replaces the consistentRead option. |  | Boolean |
| **CamelAwsDdbConsumedCapacity** (Query Scan) Constant: [`CONSUMED_CAPACITY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#CONSUMED_CAPACITY) | The capacity the operation consumed: its capacityUnits are the total Capacity Units of the table and its indexes used by the operation. |  | ConsumedCapacity |
| **CamelAwsDdbCount** (Query Scan) Constant: [`COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#COUNT) | Number of items in the response. |  | Integer |
| **CamelAwsDdbCreationDate** (DeleteTable DescribeTable UpdateTable) Constant: [`CREATION_DATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#CREATION_DATE) | The date and time when the table was created. |  | Instant |
| **CamelAwsDdbIndexName** (producer) Constant: [`INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#INDEX_NAME) | The name of a local or global secondary index of the table that Query or Scan reads instead of the table. |  | String |
| **CamelAwsDdbItem** (producer) Constant: [`ITEM`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#ITEM) | The item that PutItem writes, as a map of attribute name to AttributeValue, which must include the attributes of the primary key. It replaces an item with the same primary key. |  | Map |
| **CamelAwsDdbItems** (Query Scan) Constant: [`ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#ITEMS) | The items that Query or Scan read, each a map of attribute name to AttributeValue. |  | List |
| **CamelAwsDdbTableItemCount** (DeleteTable DescribeTable UpdateTable) Constant: [`ITEM_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#ITEM_COUNT) | The number of items in the table, which DynamoDB updates about every six hours. |  | Long |
| **CamelAwsDdbNextToken** (ExecuteStatement) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#NEXT_TOKEN) | ExecuteStatement reads it as the token of the page to read, and sets it to the token of the next page (null on the last page). A loop can page through a statement with it; remove it before running another statement, as that statement would read this page of the earlier one. |  | String |
| **CamelAwsDdbKey** (producer) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#KEY) | The primary key of the item that GetItem, UpdateItem or DeleteItem works on, as a map of attribute name to AttributeValue with all attributes of the primary key. |  | Map |
| **CamelAwsDdbKeyConditions** (producer) Constant: [`KEY_CONDITIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#KEY_CONDITIONS) | The conditions on the key attributes that select the items that Query reads, as a map of attribute name to Condition (the legacy KeyConditions parameter). Query requires a condition on the partition key. DynamoDB rejects it in a request that also has an expression, such as CamelAwsDdbFilterExpression or CamelAwsDdbProjectExpression. |  | Map |
| **CamelAwsDdbKeySchema** (DeleteTable DescribeTable UpdateTable) Constant: [`KEY_SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#KEY_SCHEMA) | The key schema of the table: the KeySchemaElement of the partition key, and of the sort key if the table has one. |  | List |
| **CamelAwsDdbLastEvaluatedKey** (Query Scan) Constant: [`LAST_EVALUATED_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#LAST_EVALUATED_KEY) | The primary key of the last item that Query or Scan read, or null when there are no more items to read. Set it as CamelAwsDdbStartKey to read the next page. |  | Map |
| **CamelAwsDdbIsTruncated** (Query Scan) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#IS_TRUNCATED) | Whether Query or Scan stopped before reading all items, because of the limit of CamelAwsDdbLimit or of the 1 MB size of a response. If true, set CamelAwsDdbLastEvaluatedKey as CamelAwsDdbStartKey to read the next page. |  | Boolean |
| **CamelAwsDdbLimit** (producer) Constant: [`LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#LIMIT) | The maximum number of items that Query or Scan reads (Limit), before the filter is applied, so fewer items can be returned. DynamoDB also stops at 1 MB of data, with or without this header. |  | Integer |
| **CamelAwsDdbOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#OPERATION) | 
The operation to perform. It replaces the operation option.

Enum values:

-   BatchGetItems
    
-   BatchWriteItems
    
-   BatchExecuteStatement
    
-   DeleteItem
    
-   DeleteTable
    
-   DescribeTable
    
-   ExecuteStatement
    
-   GetItem
    
-   PutItem
    
-   Query
    
-   Scan
    
-   TransactGetItems
    
-   TransactWriteItems
    
-   UpdateItem
    
-   UpdateTable
    





 |  | Ddb2Operations |
| **CamelAwsDdbProvisionedThroughput** (DeleteTable DescribeTable UpdateTable) Constant: [`PROVISIONED_THROUGHPUT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#PROVISIONED_THROUGHPUT) | The provisioned throughput of the table: its read and write capacity units, and the times of their last increase and decrease. |  | ProvisionedThroughputDescription |
| **CamelAwsDdbReadCapacity** (UpdateTable DescribeTable) Constant: [`READ_CAPACITY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#READ_CAPACITY) | ReadCapacityUnits property of this table. UpdateTable reads it as the read capacity to set, and DescribeTable sets it to the read capacity of the table: remove it before an UpdateTable that follows a DescribeTable, or the UpdateTable sets the capacity the DescribeTable read instead of the readCapacity option. |  | Long |
| **CamelAwsDdbReturnValues** (producer) Constant: [`RETURN_VALUES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#RETURN_VALUES) | The attributes that PutItem, UpdateItem or DeleteItem return in CamelAwsDdbAttributes (ReturnValues): NONE, ALL\_OLD, UPDATED\_OLD, ALL\_NEW or UPDATED\_NEW. PutItem and DeleteItem accept only NONE and ALL\_OLD. If not set, no attributes are returned. |  | String |
| **CamelAwsDdbScannedCount** (Scan) Constant: [`SCANNED_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#SCANNED_COUNT) | The number of items that Scan read, before the filter was applied. It differs from CamelAwsDdbCount when a filter is set. |  | Integer |
| **CamelAwsDdbScanIndexForward** (producer) Constant: [`SCAN_INDEX_FORWARD`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#SCAN_INDEX_FORWARD) | Whether Query reads the items in ascending order of the sort key (true) or in descending order (false). If not set, DynamoDB reads them in ascending order. |  | Boolean |
| **CamelAwsDdbScanFilter** (producer) Constant: [`SCAN_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#SCAN_FILTER) | The conditions that the items that Scan reads must meet to be returned, as a map of attribute name to Condition (the legacy ScanFilter parameter). DynamoDB rejects it in a request that also has an expression, such as CamelAwsDdbFilterExpression. |  | Map |
| **CamelAwsDdbStartKey** (producer) Constant: [`START_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#START_KEY) | The primary key of the item after which Query or Scan starts reading (ExclusiveStartKey): the CamelAwsDdbLastEvaluatedKey of the page before. |  | Map |
| **CamelAwsDdbTableName** (producer) Constant: [`TABLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TABLE_NAME) | The name of the table that the operation works on, instead of the table of the endpoint. The batch, transaction and PartiQL operations do not use it. |  | String |
| **CamelAwsDdbTableSize** (DeleteTable DescribeTable UpdateTable) Constant: [`TABLE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TABLE_SIZE) | The size of the table in bytes, which DynamoDB updates about every six hours. |  | Long |
| **CamelAwsDdbTableStatus** (DeleteTable DescribeTable UpdateTable) Constant: [`TABLE_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TABLE_STATUS) | 

The status of the table, such as CREATING, UPDATING, DELETING or ACTIVE.

Enum values:

-   CREATING
    
-   UPDATING
    
-   DELETING
    
-   ACTIVE
    
-   INACCESSIBLE\_ENCRYPTION\_CREDENTIALS
    
-   ARCHIVING
    
-   ARCHIVED
    
-   REPLICATION\_NOT\_AUTHORIZED
    
-   null
    





 |  | TableStatus |
| **CamelAwsDdbUpdateCondition** (producer) Constant: [`UPDATE_CONDITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#UPDATE_CONDITION) | The conditions that the item must meet for PutItem, UpdateItem or DeleteItem to change it, as a map of attribute name to ExpectedAttributeValue (the legacy Expected parameter). If the item does not meet them, the operation fails with a ConditionalCheckFailedException. |  | Map |
| **CamelAwsDdbUpdateValues** (producer) Constant: [`UPDATE_VALUES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#UPDATE_VALUES) | The changes that UpdateItem makes to the item, as a map of attribute name to AttributeValueUpdate with the new value and the action: PUT, ADD or DELETE (the legacy AttributeUpdates parameter). |  | Map |
| **CamelAwsDdbUnprocessedKeys** (BatchGetItems) Constant: [`UNPROCESSED_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#UNPROCESSED_KEYS) | The keys that BatchGetItems did not read, for example because of throttling or of the size limit of a response, in the form of CamelAwsDdbBatchItems: send them in another BatchGetItems to read them. |  | Map |
| **CamelAwsDdbWriteCapacity** (UpdateTable DescribeTable) Constant: [`WRITE_CAPACITY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#WRITE_CAPACITY) | WriteCapacityUnits property of this table. UpdateTable reads it as the write capacity to set, and DescribeTable sets it to the write capacity of the table: remove it before an UpdateTable that follows a DescribeTable, or the UpdateTable sets the capacity the DescribeTable read instead of the writeCapacity option. |  | Long |
| **CamelAwsDdbStatement** (ExecuteStatement) Constant: [`STATEMENT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#STATEMENT) | The PartiQL statement that ExecuteStatement runs. It can have ? placeholders for the values of CamelAwsDdbStatementParameters. |  | String |
| **CamelAwsDdbStatementParameters** (ExecuteStatement) Constant: [`STATEMENT_PARAMETERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#STATEMENT_PARAMETERS) | The values of the ? placeholders of the PartiQL statement, in their order in the statement. |  | List |
| **CamelAwsDdbBatchStatements** (BatchExecuteStatement) Constant: [`BATCH_STATEMENTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_STATEMENTS) | The list of PartiQL statements representing the batch to run. |  | List |
| **CamelAwsDdbExecuteStatementItems** (ExecuteStatement) Constant: [`EXECUTE_STATEMENT_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#EXECUTE_STATEMENT_ITEMS) | The items that the PartiQL statement read, each a map of attribute name to AttributeValue. It is one page of the result: see CamelAwsDdbNextToken. |  | List |
| **CamelAwsDdbBatchStatementResponse** (BatchExecuteStatement) Constant: [`BATCH_STATEMENT_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_STATEMENT_RESPONSE) | The response to each PartiQL statement in the batch. |  | List |
| **CamelAwsDdbTransactWriteItems** (TransactWriteItems) Constant: [`TRANSACT_WRITE_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_WRITE_ITEMS) | The list of TransactWriteItem objects for a transactional write. |  | List |
| **CamelAwsDdbTransactClientRequestToken** (TransactWriteItems) Constant: [`TRANSACT_CLIENT_REQUEST_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_CLIENT_REQUEST_TOKEN) | The client request token of TransactWriteItems, which makes the call idempotent: DynamoDB does not apply again a call with the same token that succeeded within the last 10 minutes. |  | String |
| **CamelAwsDdbTransactWriteConsumedCapacity** (TransactWriteItems) Constant: [`TRANSACT_WRITE_CONSUMED_CAPACITY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_WRITE_CONSUMED_CAPACITY) | The capacity that TransactWriteItems consumed. It is always an empty list, as the request does not ask DynamoDB for it (ReturnConsumedCapacity). |  | List |
| **CamelAwsDdbTransactWriteItemCollectionMetrics** (TransactWriteItems) Constant: [`TRANSACT_WRITE_ITEM_COLLECTION_METRICS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_WRITE_ITEM_COLLECTION_METRICS) | The item collection metrics of TransactWriteItems. It is always an empty map, as the request does not ask DynamoDB for them (ReturnItemCollectionMetrics). |  | Map |
| **CamelAwsDdbTransactGetItems** (TransactGetItems) Constant: [`TRANSACT_GET_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_GET_ITEMS) | The list of TransactGetItem objects for a transactional read. |  | List |
| **CamelAwsDdbTransactGetResponse** (TransactGetItems) Constant: [`TRANSACT_GET_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#TRANSACT_GET_RESPONSE) | The items that TransactGetItems read: an ItemResponse for each TransactGetItem of CamelAwsDdbTransactGetItems, in the same order. |  | List |
| **CamelAwsDdbBatchWriteItems** (BatchWriteItems) Constant: [`BATCH_WRITE_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_WRITE_ITEMS) | A map of table names to lists of WriteRequest objects for batch writes. |  | Map |
| **CamelAwsDdbBatchWriteUnprocessedItems** (BatchWriteItems) Constant: [`BATCH_WRITE_UNPROCESSED_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#BATCH_WRITE_UNPROCESSED_ITEMS) | The write requests that BatchWriteItems did not process, for example because of throttling, in the form of CamelAwsDdbBatchWriteItems: send them in another BatchWriteItems to process them. |  | Map |
| **CamelAwsDdbFilterExpression** (Query Scan) Constant: [`FILTER_EXPRESSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#FILTER_EXPRESSION) | The filter expression (FilterExpression) that the items that Query or Scan reads must meet to be returned. DynamoDB rejects it in a request that also has a legacy parameter, such as the CamelAwsDdbKeyConditions of Query or CamelAwsDdbScanFilter. |  | String |
| **CamelAwsDdbFilterExpressionAttributeNames** (Query Scan) Constant: [`FILTER_EXPRESSION_ATTRIBUTE_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#FILTER_EXPRESSION_ATTRIBUTE_NAMES) | The attribute names of the placeholders (#name) in the filter and projection expressions of Query or Scan, as a map of placeholder to attribute name (ExpressionAttributeNames). |  | Map |
| **CamelAwsDdbFilterExpressionAttributeValues** (Query Scan) Constant: [`FILTER_EXPRESSION_ATTRIBUTE_VALUES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#FILTER_EXPRESSION_ATTRIBUTE_VALUES) | The values of the placeholders (:value) in the filter expression of Query or Scan, as a map of placeholder to AttributeValue (ExpressionAttributeValues). |  | Map |
| **CamelAwsDdbProjectExpression** (Query Scan) Constant: [`PROJECT_EXPRESSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddb/Ddb2Constants.html#PROJECT_EXPRESSION) | The projection expression (ProjectionExpression) of Query or Scan: the attributes to read, separated by commas. If not set, all attributes are read. DynamoDB rejects it in a request that also has a legacy parameter, such as CamelAwsDdbAttributeNames or the CamelAwsDdbKeyConditions of Query. |  | String |

## Message Body

The message body at each side of the AWS DynamoDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operations take their input from headers, such as the item in CamelAwsDdbItem and the key in CamelAwsDdbKey as maps of the AttributeValue of the AWS SDK, or the PartiQL statement in CamelAwsDdbStatement. |
| **Producer output** | `unchanged` | Unchanged for every operation: the result is in headers, such as CamelAwsDdbAttributes for the item operations, CamelAwsDdbItems for Query and Scan, and CamelAwsDdbExecuteStatementItems for ExecuteStatement. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).