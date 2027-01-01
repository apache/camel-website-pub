# Azure CosmosDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store JSON documents in Azure Cosmos DB, read them, and react when they change. The component works with accounts of the type _Azure Cosmos DB for NoSQL_.

-   **Category**: Cloud, Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.10
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-cosmosdb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-cosmosdb.md) (JVM only)
-   **Secrets**: [`accountKey`](#_endpoint_query_option_accountKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure cosmos-db` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-cosmosdb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-cosmosdb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-cosmosdb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-cosmosdb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (32) | [Message Headers](#_generated_headers) (23) | [Message Body](#_generated_body)

## Example

This route stores an order. The body is JSON, such as `{"id": "1001", "customer": "acme", "total": 250}`:

**Java**

```java
from("direct:order")
    .setHeader("CamelAzureCosmosDbItemPartitionKey", jq(".customer"))
    .to("azure-cosmosdb:shop/orders?operation=upsertItem");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelAzureCosmosDbItemPartitionKey">
    <jq>.customer</jq>
  </setHeader>
  <to uri="azure-cosmosdb:shop/orders?operation=upsertItem"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelAzureCosmosDbItemPartitionKey
            expression:
              jq:
                expression: .customer
        - to:
            uri: azure-cosmosdb:shop/orders
            parameters:
              operation: upsertItem
```

After the colon, you have the name of the database and of the container. Both must exist. The address of your account is in `application.properties`:

```properties
camel.component.azure-cosmosdb.credential-type = AZURE_IDENTITY
camel.component.azure-cosmosdb.database-endpoint = https://myaccount.documents.azure.com:443/
```

-   **An item** needs an `id`, which is a text.
    
-   **The partition key** is the field that Cosmos DB uses to spread the items. You choose it when you create the container, here `/customer`. The header must have the same value as this field of the item.
    
-   **The body** can be JSON, a `Map` or an object of your own class. It is one item, so [split](eips/split-eip.md) a list first.
    
-   **Afterwards**, the body is the item as it is stored, with a few more fields, such as `_etag`. When you do not need it, set `contentResponseOnWriteEnabled=false`, which saves traffic. The body is then empty.
    

`upsertItem` replaces an item that exists already. `createItem` fails instead.

## Read Items

When you know the ID and the partition key, `readItem` is the fastest and cheapest way. `queryItems` finds items with SQL:

**Java**

```java
from("direct:readOrder")
    .setHeader("CamelAzureCosmosDbItemId", simple("${header.orderId}"))
    .setHeader("CamelAzureCosmosDbItemPartitionKey", simple("${header.customer}"))
    .to("azure-cosmosdb:shop/orders?operation=readItem")
    .log("The total is ${body[total]}");

from("direct:bigOrders")
    .setHeader("CamelAzureCosmosDbQuery",
        constant("SELECT * FROM c WHERE c.total > 1000"))
    .to("azure-cosmosdb:shop/orders?operation=queryItems")
    .log("${body.size} big orders");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:readOrder"/>
    <setHeader name="CamelAzureCosmosDbItemId">
      <simple>${header.orderId}</simple>
    </setHeader>
    <setHeader name="CamelAzureCosmosDbItemPartitionKey">
      <simple>${header.customer}</simple>
    </setHeader>
    <to uri="azure-cosmosdb:shop/orders?operation=readItem"/>
    <log message="The total is ${body[total]}"/>
  </route>
  <route>
    <from uri="direct:bigOrders"/>
    <setHeader name="CamelAzureCosmosDbQuery">
      <constant>SELECT * FROM c WHERE c.total > 1000</constant>
    </setHeader>
    <to uri="azure-cosmosdb:shop/orders?operation=queryItems"/>
    <log message="${body.size} big orders"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:readOrder
      steps:
        - setHeader:
            name: CamelAzureCosmosDbItemId
            expression:
              simple:
                expression: "${header.orderId}"
        - setHeader:
            name: CamelAzureCosmosDbItemPartitionKey
            expression:
              simple:
                expression: "${header.customer}"
        - to:
            uri: azure-cosmosdb:shop/orders
            parameters:
              operation: readItem
        - log:
            message: "The total is ${body[total]}"
- route:
    from:
      uri: direct:bigOrders
      steps:
        - setHeader:
            name: CamelAzureCosmosDbQuery
            expression:
              constant:
                expression: "SELECT * FROM c WHERE c.total > 1000"
        - to:
            uri: azure-cosmosdb:shop/orders
            parameters:
              operation: queryItems
        - log:
            message: "${body.size} big orders"
```

`readItem` gives a `Map`, and the route fails when there is no such item. `queryItems` gives a `List` of maps, which is empty when nothing was found.

> **Warning**
> A query has no parameters. Do not put a value into it that comes from outside, or somebody can read other items with it. Use `readItem` for such a value, or `readAllItems`, which reads all items with one partition key.

## React to Changes

This route gets each order that is new or has changed:

**Java**

```java
from("azure-cosmosdb:shop/orders?createLeaseContainerIfNotExists=true")
    .split(body())
        .log("${body[id]} has changed");
```

**XML**

```xml
<route>
  <from uri="azure-cosmosdb:shop/orders?createLeaseContainerIfNotExists=true"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[id]} has changed"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-cosmosdb:shop/orders
      parameters:
        createLeaseContainerIfNotExists: true
      steps:
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[id]} has changed"
```

The body is a `List` with up to 100 items, each as a `Map`. You get the item as it is now, and not what has changed in it. When an item changes twice within a short time, you may get only the last state.

> **Warning**
> You do not hear about deleted items. Let your application mark an item as deleted first, with a field of its own.

**The place is stored** in a second container, `camel-lease`. So after a restart, Camel goes on from there. With the login `AZURE_IDENTITY`, Camel cannot create this container. Create it yourself, with the partition key `/id`, and leave out the option.

**The first time**, Camel gets only the changes from now on. To get all items that are there already, add `changeFeedProcessorOptions=#fromStart` to the endpoint, and this to `application.properties`:

```properties
camel.beans.fromStart = #class:com.azure.cosmos.models.ChangeFeedProcessorOptions
camel.beans.fromStart.startFromBeginning = true
```

**Several instances** of your application share the work, when they use the same container for their places. Another application that needs all changes too must use its own, with `leaseContainerName`.

### When Something Goes Wrong

When your route fails, Camel gets the **whole list again** some seconds later, until your route works. The changes after it wait. So one bad item can stop everything.

This is also so when only one item in the splitter fails: the others are still done, and then done again with the next try. So let a [Dead Letter Channel](eips/dead-letter-channel.md) keep the items that fail. They then count as done, and the list does not come again. And make sure that it does no harm when your route gets an item twice.

### When Cosmos DB Is Down

When Camel cannot reach Cosmos DB at the start, or the container for the places is missing, your application starts anyway. Camel tries again, after 1 second at first and later every 30 seconds.

With the [health checks](../../manual/health-check.md) for consumers, the application is not ready until this has worked, and the check shows the last error. After that, the check does not look at the connection again.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAzureCosmosDbOperation`. The names of all headers start with `CamelAzureCosmosDb`, which is left out here. Each one has an option with the same name.

  
| Operation | What it does | Headers that it needs |
| --- | --- | --- |
| **Items** |
| `createItem` | Stores a new item. Fails when there is one with this ID | `ItemPartitionKey` |
| `upsertItem` | Stores an item, and replaces an old one | `ItemPartitionKey` |
| `replaceItem` | Replaces an item. Fails when there is none | `ItemId`, `ItemPartitionKey` |
| `readItem` | Reads one item | `ItemId`, `ItemPartitionKey` |
| `readAllItems` | Reads all items with one partition key | `ItemPartitionKey` |
| `queryItems` | Finds items | `Query` |
| `deleteItem` | Deletes an item | `ItemId`, `ItemPartitionKey` |
| **Containers** |
| `listContainers`, `queryContainers` | Lists the containers of a database | `Query` for the second one |
| `createContainer` | Creates a container | `ContainerPartitionKeyPath`, such as `/customer` |
| `replaceContainerThroughput` | Changes what the container may use | `ThroughputProperties` |
| `deleteContainer` | **Deletes a container with all its items** |  |
| **Databases** |
| `listDatabases`, `queryDatabases` | Lists the databases | `Query` for the second one |
| `createDatabase` | Creates a database |  |
| `replaceDatabaseThroughput` | Changes what the database may use | `ThroughputProperties` |
| `deleteDatabase` | **Deletes a database with all its containers** |  |

The headers `DatabaseName` and `ContainerName` replace the names in the endpoint. Without an operation, Camel lists the databases.

`ThroughputProperties` is an object of the Azure library, such as `ThroughputProperties.createManualThroughput(700)`.

> **Note**
> A text or a file as the body must be in UTF-8. For another charset, use `convertBodyTo` with the type `String` first.

## Login

Tell Camel to log in the same way as the Azure command line:

```properties
camel.component.azure-cosmosdb.credential-type = AZURE_IDENTITY
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs.

Cosmos DB has roles of its own, which you do not find with the other roles in the portal. Your user or the identity needs the role _Cosmos DB Built-in Data Contributor_:

```bash
az cosmosdb sql role assignment create --resource-group shop --account-name myaccount \
  --role-definition-name "Cosmos DB Built-in Data Contributor" \
  --principal-id THE-ID-OF-THE-USER-OR-IDENTITY --scope "/"
```

This role is only for items. To create or delete databases and containers from Camel, you need the key of the account. This is also the default, when you do not set the `credential-type`:

```properties
camel.component.azure-cosmosdb.account-key = {{env:COSMOS_KEY}}
```

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Behind a Firewall

By default, Camel opens connections directly to the servers that have your data, on many ports. This is fast, but a firewall may stop it. With `connectionMode=GATEWAY`, everything goes over HTTPS and one address.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure cosmos-db
```

The command prints the `accessKey`. Tell Camel to use the server, and to create the database and the container:

```properties
camel.component.azure-cosmosdb.database-endpoint = https://localhost:4577
camel.component.azure-cosmosdb.account-key = THE-ACCESS-KEY
camel.component.azure-cosmosdb.connection-mode = GATEWAY
camel.component.azure-cosmosdb.create-database-if-not-exists = true
camel.component.azure-cosmosdb.create-container-if-not-exists = true
camel.component.azure-cosmosdb.container-partition-key-path = /customer
```

The server has its own certificate. These two variables let the Azure library accept it. They are only for tests:

```bash
export COSMOS_EMULATOR_HOST=localhost
export COSMOS_EMULATOR_SERVER_CERTIFICATE_VALIDATION_DISABLED=true
camel run orders.camel.yaml
```

This server does not tell you about changes. To try a route that reacts to changes, use the [emulator of Microsoft](https://learn.microsoft.com/azure/cosmos-db/emulator-linux) in the same way, on its port 8081.

## Your Own Client

When there is exactly one `CosmosAsyncClient` in the registry, Camel uses it, and none of the options for the address and the login. See [Your Own Client](azure-summary.md#_your_own_client) on the Azure page.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure CosmosDB endpoint is configured using URI syntax:

```
azure-cosmosdb:databaseName/containerName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **databaseName** (common) | The name of the database. The consumer requires it. The producer uses it for each operation except listDatabases and queryDatabases, and the CamelAzureCosmosDbDatabaseName header replaces it. |  | String |
| **containerName** (common) | The name of the container. The consumer requires it, and receives the changes of this container. The producer uses it for the operations on a container and on its items, and the CamelAzureCosmosDbContainerName header replaces it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientTelemetryEnabled** (common) | **Deprecated** Whether to enable client telemetry. Deprecation note: Has no effect: the azure-cosmos SDK ignores this flag, as it can no longer send client telemetry to the service. | false | boolean |
| **connectionMode** (common) | 
The connection mode of the client: DIRECT, over TCP to the replicas of the account, or GATEWAY, over HTTPS through the gateway of the account. The gateway mode serves the clients that cannot open the connections of the direct mode, for example behind a firewall, and the emulators that serve the gateway mode only.

Enum values:

-   GATEWAY
    
-   DIRECT
    





 | DIRECT | ConnectionMode |
| **connectionSharingAcrossClientsEnabled** (common) | Whether the client shares its connections in Direct mode with the other clients of the JVM that enable this option, such as the clients of other endpoints or of other accounts. The connection settings of the first of these clients, such as its timeouts, then apply to all of them. | false | boolean |
| **consistencyLevel** (common) | 

The default consistency level of the requests of the client. It must be the same as or weaker than the default consistency level of the account. From the strongest to the weakest: Strong, BoundedStaleness, Session, ConsistentPrefix and Eventual.

Enum values:

-   Strong
    
-   BoundedStaleness
    
-   Session
    
-   Eventual
    
-   ConsistentPrefix
    





 | Session | ConsistencyLevel |
| **containerPartitionKeyPath** (common) | The partition key path of a container that the component creates, for example /myPartitionKey. A / is added in front when it is missing. Required by createContainer and when createContainerIfNotExists is true, and the CamelAzureCosmosDbContainerPartitionKeyPath header replaces it for the producer. |  | String |
| **contentResponseOnWriteEnabled** (common) | Whether Cosmos DB returns the item in the response of createItem, upsertItem and replaceItem, which the producer then sets as the body. If false, the body is null after these operations, which saves network traffic. The consumer requires true: its change feed processor fails to start with false. | true | boolean |
| **cosmosAsyncClient** (common) | **Autowired** To use a custom com.azure.cosmos.CosmosAsyncClient for all requests. When this option is set or autowired, the databaseEndpoint, accountKey, credentialType, consistencyLevel, preferredRegions, clientTelemetryEnabled, connectionSharingAcrossClientsEnabled, multipleWriteRegionsEnabled, readRequestsFallbackEnabled and contentResponseOnWriteEnabled options and the connectionMode option are not used. The endpoint does not close a client that is set or autowired. |  | CosmosAsyncClient |
| **createContainerIfNotExists** (common) | Whether to create the container when it does not exist, with the containerPartitionKeyPath and throughputProperties options, and the indexingPolicy option for the producer. The consumer creates it when it starts, and the producer before replaceContainerThroughput and each operation on items except deleteItem. The CamelAzureCosmosDbCreateContainerIfNotExist header replaces it for the producer. | false | boolean |
| **createDatabaseIfNotExists** (common) | Whether to create the database when it does not exist, with the throughputProperties option. The consumer creates it when it starts, and the producer before each operation on the database, its containers or their items, except deleteDatabase and deleteContainer. The CamelAzureCosmosDbCreateDatabaseIfNotExist header replaces it for the producer. | false | boolean |
| **databaseEndpoint** (common) | The URI of the Azure Cosmos DB account, for example [https://myaccount.documents.azure.com:443/](https://myaccount.documents.azure.com:443/). Required unless the cosmosAsyncClient option is set, which replaces it. |  | String |
| **multipleWriteRegionsEnabled** (common) | Whether the client sends writes to any writable region of a geo-replicated account, in the order of preferredRegions. Has no effect unless multi-region writes are enabled on the account. | true | boolean |
| **preferredRegions** (common) | A comma-separated list of the preferred regions of a geo-replicated account, in order of preference, for example East US,West US. The client sends its requests to the first available region of this list. |  | String |
| **readRequestsFallbackEnabled** (common) | Whether the client can send reads to the other regions of the account, for example when a region is not available. Has no effect unless the account has more than one region. | true | boolean |
| **throughputProperties** (common) | The throughput, as a com.azure.cosmos.models.ThroughputProperties, for createDatabase, createContainer, replaceDatabaseThroughput and replaceContainerThroughput, and for the databases and containers that the create\*IfNotExists options create, the lease database and lease container included. The CamelAzureCosmosDbThroughputProperties header replaces it for the producer. |  | ThroughputProperties |
| **changeFeedProcessorOptions** (consumer) | The com.azure.cosmos.models.ChangeFeedProcessorOptions of the change feed processor, for example to start from the beginning of the change feed or from a point in time. If not set, the defaults of the SDK apply: at most 100 items per batch, a lease renew interval of 17 seconds, a lease acquire interval of 13 seconds, a lease expiration interval of 60 seconds, a feed poll delay of 5 seconds, no maximum scale count, and only the changes after the first start. |  | ChangeFeedProcessorOptions |
| **createLeaseContainerIfNotExists** (consumer) | Whether the consumer creates the lease container when it does not exist, with the partition key path /id and the throughputProperties option. | false | boolean |
| **createLeaseDatabaseIfNotExists** (consumer) | Whether the consumer creates the lease database when it does not exist, with the throughputProperties option. | false | boolean |
| **hostName** (consumer) | The name of the host, which identifies this consumer in the leases of the change feed processor. The consumers that share a lease container need different names. If not set, a random name is generated each time the change feed processor is built. |  | String |
| **leaseContainerName** (consumer) | The name of the lease container, where the change feed processor of the consumer stores how far it has processed each range of the feed and which host processes it. The consumers that use the same lease container for the same container share the work of processing its changes. The lease container must have the partition key path /id. | camel-lease | String |
| **leaseDatabaseName** (consumer) | The name of the database of the lease container. If not set, the database of the databaseName option is used. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **itemId** (producer) | The id of the item for readItem, replaceItem and deleteItem. The CamelAzureCosmosDbItemId header replaces it. |  | String |
| **itemPartitionKey** (producer) | The value of the partition key of the item, as a String, for createItem, upsertItem, replaceItem, deleteItem and readItem, and of the items that readAllItems reads. If not set, the partition key value is null. The CamelAzureCosmosDbItemPartitionKey header replaces it. |  | String |
| **operation** (producer) | 

The operation that the producer performs. The operations on a database use databaseName, and the operations on a container or its items also use containerName. The CamelAzureCosmosDbOperation header replaces this option.

Enum values:

-   listDatabases
    
-   createDatabase
    
-   queryDatabases
    
-   deleteDatabase
    
-   createContainer
    
-   replaceDatabaseThroughput
    
-   listContainers
    
-   queryContainers
    
-   deleteContainer
    
-   replaceContainerThroughput
    
-   createItem
    
-   upsertItem
    
-   deleteItem
    
-   replaceItem
    
-   readItem
    
-   readAllItems
    
-   queryItems
    





 | listDatabases | CosmosDbOperationsDefinition |
| **query** (producer) | The SQL query of queryDatabases, queryContainers and queryItems, for example SELECT \* FROM c WHERE c.id = '1'. The CamelAzureCosmosDbQuery header replaces it. |  | String |
| **queryRequestOptions** (producer) | The com.azure.cosmos.models.CosmosQueryRequestOptions of queryDatabases, listContainers, queryContainers, readAllItems and queryItems, for example to set the maximum number of items per page. The CamelAzureCosmosDbQueryRequestOptions header replaces it. |  | CosmosQueryRequestOptions |
| **indexingPolicy** (producer (advanced)) | The com.azure.cosmos.models.IndexingPolicy of a container that the producer creates, with createContainer or because createContainerIfNotExists is true. If not set, the container gets the default indexing policy of Cosmos DB. The CamelAzureCosmosDbIndexingPolicy header replaces it, and the consumer does not use it. |  | IndexingPolicy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **accountKey** (security) | The key of the Azure Cosmos DB account, a read-write key or a read-only key, that authorizes the requests when credentialType is SHARED\_ACCOUNT\_KEY. Not used when the cosmosAsyncClient option is set. |  | String |
| **credentialType** (security) | 

How the client authenticates. SHARED\_ACCOUNT\_KEY: with the accountKey option. AZURE\_IDENTITY: with a DefaultAzureCredential of the Azure Identity library, which finds the credentials in the environment, such as environment variables, a managed identity or the Azure CLI. Not used when the cosmosAsyncClient option is set.

Enum values:

-   SHARED\_ACCOUNT\_KEY
    
-   AZURE\_IDENTITY
    





 | SHARED\_ACCOUNT\_KEY | CredentialType |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-cosmosdb.`

All 32 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientTelemetryEnabled** (common) | **Deprecated** Whether to enable client telemetry. Deprecation note: Has no effect: the azure-cosmos SDK ignores this flag, as it can no longer send client telemetry to the service. | false | boolean |
| **configuration** (common) | The configuration of the component. Each endpoint that the component creates starts from a copy of it, to which the options of the endpoint are applied. |  | CosmosDbConfiguration |
| **connectionMode** (common) | 
The connection mode of the client: DIRECT, over TCP to the replicas of the account, or GATEWAY, over HTTPS through the gateway of the account. The gateway mode serves the clients that cannot open the connections of the direct mode, for example behind a firewall, and the emulators that serve the gateway mode only.

Enum values:

-   GATEWAY
    
-   DIRECT
    





 | DIRECT | ConnectionMode |
| **connectionSharingAcrossClientsEnabled** (common) | Whether the client shares its connections in Direct mode with the other clients of the JVM that enable this option, such as the clients of other endpoints or of other accounts. The connection settings of the first of these clients, such as its timeouts, then apply to all of them. | false | boolean |
| **consistencyLevel** (common) | 

The default consistency level of the requests of the client. It must be the same as or weaker than the default consistency level of the account. From the strongest to the weakest: Strong, BoundedStaleness, Session, ConsistentPrefix and Eventual.

Enum values:

-   Strong
    
-   BoundedStaleness
    
-   Session
    
-   Eventual
    
-   ConsistentPrefix
    





 | Session | ConsistencyLevel |
| **containerPartitionKeyPath** (common) | The partition key path of a container that the component creates, for example /myPartitionKey. A / is added in front when it is missing. Required by createContainer and when createContainerIfNotExists is true, and the CamelAzureCosmosDbContainerPartitionKeyPath header replaces it for the producer. |  | String |
| **contentResponseOnWriteEnabled** (common) | Whether Cosmos DB returns the item in the response of createItem, upsertItem and replaceItem, which the producer then sets as the body. If false, the body is null after these operations, which saves network traffic. The consumer requires true: its change feed processor fails to start with false. | true | boolean |
| **cosmosAsyncClient** (common) | **Autowired** To use a custom com.azure.cosmos.CosmosAsyncClient for all requests. When this option is set or autowired, the databaseEndpoint, accountKey, credentialType, consistencyLevel, preferredRegions, clientTelemetryEnabled, connectionSharingAcrossClientsEnabled, multipleWriteRegionsEnabled, readRequestsFallbackEnabled and contentResponseOnWriteEnabled options and the connectionMode option are not used. The endpoint does not close a client that is set or autowired. |  | CosmosAsyncClient |
| **createContainerIfNotExists** (common) | Whether to create the container when it does not exist, with the containerPartitionKeyPath and throughputProperties options, and the indexingPolicy option for the producer. The consumer creates it when it starts, and the producer before replaceContainerThroughput and each operation on items except deleteItem. The CamelAzureCosmosDbCreateContainerIfNotExist header replaces it for the producer. | false | boolean |
| **createDatabaseIfNotExists** (common) | Whether to create the database when it does not exist, with the throughputProperties option. The consumer creates it when it starts, and the producer before each operation on the database, its containers or their items, except deleteDatabase and deleteContainer. The CamelAzureCosmosDbCreateDatabaseIfNotExist header replaces it for the producer. | false | boolean |
| **databaseEndpoint** (common) | The URI of the Azure Cosmos DB account, for example [https://myaccount.documents.azure.com:443/](https://myaccount.documents.azure.com:443/). Required unless the cosmosAsyncClient option is set, which replaces it. |  | String |
| **multipleWriteRegionsEnabled** (common) | Whether the client sends writes to any writable region of a geo-replicated account, in the order of preferredRegions. Has no effect unless multi-region writes are enabled on the account. | true | boolean |
| **preferredRegions** (common) | A comma-separated list of the preferred regions of a geo-replicated account, in order of preference, for example East US,West US. The client sends its requests to the first available region of this list. |  | String |
| **readRequestsFallbackEnabled** (common) | Whether the client can send reads to the other regions of the account, for example when a region is not available. Has no effect unless the account has more than one region. | true | boolean |
| **throughputProperties** (common) | The throughput, as a com.azure.cosmos.models.ThroughputProperties, for createDatabase, createContainer, replaceDatabaseThroughput and replaceContainerThroughput, and for the databases and containers that the create\*IfNotExists options create, the lease database and lease container included. The CamelAzureCosmosDbThroughputProperties header replaces it for the producer. |  | ThroughputProperties |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **changeFeedProcessorOptions** (consumer) | The com.azure.cosmos.models.ChangeFeedProcessorOptions of the change feed processor, for example to start from the beginning of the change feed or from a point in time. If not set, the defaults of the SDK apply: at most 100 items per batch, a lease renew interval of 17 seconds, a lease acquire interval of 13 seconds, a lease expiration interval of 60 seconds, a feed poll delay of 5 seconds, no maximum scale count, and only the changes after the first start. |  | ChangeFeedProcessorOptions |
| **createLeaseContainerIfNotExists** (consumer) | Whether the consumer creates the lease container when it does not exist, with the partition key path /id and the throughputProperties option. | false | boolean |
| **createLeaseDatabaseIfNotExists** (consumer) | Whether the consumer creates the lease database when it does not exist, with the throughputProperties option. | false | boolean |
| **hostName** (consumer) | The name of the host, which identifies this consumer in the leases of the change feed processor. The consumers that share a lease container need different names. If not set, a random name is generated each time the change feed processor is built. |  | String |
| **leaseContainerName** (consumer) | The name of the lease container, where the change feed processor of the consumer stores how far it has processed each range of the feed and which host processes it. The consumers that use the same lease container for the same container share the work of processing its changes. The lease container must have the partition key path /id. | camel-lease | String |
| **leaseDatabaseName** (consumer) | The name of the database of the lease container. If not set, the database of the databaseName option is used. |  | String |
| **itemId** (producer) | The id of the item for readItem, replaceItem and deleteItem. The CamelAzureCosmosDbItemId header replaces it. |  | String |
| **itemPartitionKey** (producer) | The value of the partition key of the item, as a String, for createItem, upsertItem, replaceItem, deleteItem and readItem, and of the items that readAllItems reads. If not set, the partition key value is null. The CamelAzureCosmosDbItemPartitionKey header replaces it. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 

The operation that the producer performs. The operations on a database use databaseName, and the operations on a container or its items also use containerName. The CamelAzureCosmosDbOperation header replaces this option.

Enum values:

-   listDatabases
    
-   createDatabase
    
-   queryDatabases
    
-   deleteDatabase
    
-   createContainer
    
-   replaceDatabaseThroughput
    
-   listContainers
    
-   queryContainers
    
-   deleteContainer
    
-   replaceContainerThroughput
    
-   createItem
    
-   upsertItem
    
-   deleteItem
    
-   replaceItem
    
-   readItem
    
-   readAllItems
    
-   queryItems
    





 | listDatabases | CosmosDbOperationsDefinition |
| **query** (producer) | The SQL query of queryDatabases, queryContainers and queryItems, for example SELECT \* FROM c WHERE c.id = '1'. The CamelAzureCosmosDbQuery header replaces it. |  | String |
| **queryRequestOptions** (producer) | The com.azure.cosmos.models.CosmosQueryRequestOptions of queryDatabases, listContainers, queryContainers, readAllItems and queryItems, for example to set the maximum number of items per page. The CamelAzureCosmosDbQueryRequestOptions header replaces it. |  | CosmosQueryRequestOptions |
| **indexingPolicy** (producer (advanced)) | The com.azure.cosmos.models.IndexingPolicy of a container that the producer creates, with createContainer or because createContainerIfNotExists is true. If not set, the container gets the default indexing policy of Cosmos DB. The CamelAzureCosmosDbIndexingPolicy header replaces it, and the consumer does not use it. |  | IndexingPolicy |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **accountKey** (security) | The key of the Azure Cosmos DB account, a read-write key or a read-only key, that authorizes the requests when credentialType is SHARED\_ACCOUNT\_KEY. Not used when the cosmosAsyncClient option is set. |  | String |
| **credentialType** (security) | 

How the client authenticates. SHARED\_ACCOUNT\_KEY: with the accountKey option. AZURE\_IDENTITY: with a DefaultAzureCredential of the Azure Identity library, which finds the credentials in the environment, such as environment variables, a managed identity or the Azure CLI. Not used when the cosmosAsyncClient option is set.

Enum values:

-   SHARED\_ACCOUNT\_KEY
    
-   AZURE\_IDENTITY
    





 | SHARED\_ACCOUNT\_KEY | CredentialType |

## Message Headers

The Azure CosmosDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureCosmosDbDatabaseName** (producer) Constant: [`DATABASE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#DATABASE_NAME) | The name of the database. Replaces the databaseName option. |  | String |
| **CamelAzureCosmosDbContainerName** (producer) Constant: [`CONTAINER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#CONTAINER_NAME) | The name of the container. Replaces the containerName option. |  | String |
| **CamelAzureCosmosDbOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#OPERATION) | 
The operation that the producer performs. Replaces the operation option.

Enum values:

-   listDatabases
    
-   createDatabase
    
-   queryDatabases
    
-   deleteDatabase
    
-   createContainer
    
-   replaceDatabaseThroughput
    
-   listContainers
    
-   queryContainers
    
-   deleteContainer
    
-   replaceContainerThroughput
    
-   createItem
    
-   upsertItem
    
-   deleteItem
    
-   replaceItem
    
-   readItem
    
-   readAllItems
    
-   queryItems
    





 |  | CosmosDbOperationsDefinition |
| **CamelAzureCosmosDbQuery** (producer) Constant: [`QUERY`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#QUERY) | The SQL query of queryDatabases, queryContainers and queryItems. Replaces the query option. |  | String |
| **CamelAzureCosmosDbQueryRequestOptions** (producer) Constant: [`QUERY_REQUEST_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#QUERY_REQUEST_OPTIONS) | The options of queryDatabases, listContainers, queryContainers, readAllItems and queryItems. Replaces the queryRequestOptions option. |  | CosmosQueryRequestOptions |
| **CamelAzureCosmosDbCreateDatabaseIfNotExist** (producer) Constant: [`CREATE_DATABASE_IF_NOT_EXIST`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#CREATE_DATABASE_IF_NOT_EXIST) | Whether to create the database when it does not exist. Replaces the createDatabaseIfNotExists option. |  | Boolean |
| **CamelAzureCosmosDbCreateContainerIfNotExist** (producer) Constant: [`CREATE_CONTAINER_IF_NOT_EXIST`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#CREATE_CONTAINER_IF_NOT_EXIST) | Whether to create the container when it does not exist. Replaces the createContainerIfNotExists option. |  | Boolean |
| **CamelAzureCosmosDbIndexingPolicy** (producer) Constant: [`INDEXING_POLICY`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#INDEXING_POLICY) | The indexing policy of a container that the producer creates. Replaces the indexingPolicy option. |  | IndexingPolicy |
| **CamelAzureCosmosDbThroughputProperties** (producer) Constant: [`THROUGHPUT_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#THROUGHPUT_PROPERTIES) | The throughput of a database or container that the producer creates, and the new throughput of replaceDatabaseThroughput and replaceContainerThroughput. Replaces the throughputProperties option. |  | ThroughputProperties |
| **CamelAzureCosmosDbDatabaseRequestOptions** (producer) Constant: [`DATABASE_REQUEST_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#DATABASE_REQUEST_OPTIONS) | The request options of deleteDatabase. |  | CosmosDatabaseRequestOptions |
| **CamelAzureCosmosDbContainerPartitionKeyPath** (producer) Constant: [`CONTAINER_PARTITION_KEY_PATH`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#CONTAINER_PARTITION_KEY_PATH) | The partition key path of a container that the producer creates. Replaces the containerPartitionKeyPath option. |  | String |
| **CamelAzureCosmosDbContainerRequestOptions** (producer) Constant: [`CONTAINER_REQUEST_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#CONTAINER_REQUEST_OPTIONS) | The request options of deleteContainer. |  | CosmosContainerRequestOptions |
| **CamelAzureCosmosDbItemPartitionKey** (producer) Constant: [`ITEM_PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#ITEM_PARTITION_KEY) | The value of the partition key of the item for createItem, upsertItem, replaceItem, deleteItem and readItem, and of the items that readAllItems reads. Replaces the itemPartitionKey option. A com.azure.cosmos.models.PartitionKey is used as it is, for example for a partition key value that is a number or a boolean; any other value is converted to a String. |  | PartitionKey |
| **CamelAzureCosmosDbItemRequestOptions** (producer) Constant: [`ITEM_REQUEST_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#ITEM_REQUEST_OPTIONS) | The request options of createItem, upsertItem, replaceItem, deleteItem and readItem. |  | CosmosItemRequestOptions |
| **CamelAzureCosmosDbItemId** (producer) Constant: [`ITEM_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#ITEM_ID) | The id of the item for readItem, replaceItem and deleteItem. Replaces the itemId option. |  | String |
| **CamelAzureCosmosDbResourceId** (producer) Constant: [`RESOURCE_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#RESOURCE_ID) | The resource id of the database or container, set by the operations on a database or a container that get its properties back, such as createDatabase and createContainer. |  | String |
| **CamelAzureCosmosDbEtag** (producer) Constant: [`E_TAG`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#E_TAG) | The entity tag of the database, container, throughput or item that the operation returns. |  | String |
| **CamelAzureCosmosDbTimestamp** (producer) Constant: [`TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#TIMESTAMP) | The time of the last update of the database, container or throughput that the operation returns. |  | Instant |
| **CamelAzureCosmosDbResponseHeaders** (producer) Constant: [`RESPONSE_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#RESPONSE_HEADERS) | The headers of the response of Cosmos DB, for all operations except listDatabases, queryDatabases, listContainers, queryContainers, readAllItems and queryItems. |  | Map |
| **CamelAzureCosmosDbStatusCode** (producer) Constant: [`STATUS_CODE`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#STATUS_CODE) | The HTTP status code of the response of Cosmos DB, for all operations except listDatabases, queryDatabases, listContainers, queryContainers, readAllItems and queryItems. |  | Integer |
| **CamelAzureCosmosDbDefaultTimeToLiveInSeconds** (producer) Constant: [`DEFAULT_TIME_TO_LIVE_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#DEFAULT_TIME_TO_LIVE_SECONDS) | The default time to live of the items of the container, in seconds, set by the operations on a container that get its properties back, such as createContainer. |  | Integer |
| **CamelAzureCosmosDbManualThroughput** (producer) Constant: [`MANUAL_THROUGHPUT`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#MANUAL_THROUGHPUT) | The manual throughput, in request units per second, after replaceDatabaseThroughput or replaceContainerThroughput. |  | Integer |
| **CamelAzureCosmosDbAutoscaleMaxThroughput** (producer) Constant: [`AUTOSCALE_MAX_THROUGHPUT`](https://javadoc.io/doc/org.apache.camel/camel-azure-cosmosdb/latest/org/apache/camel/component/azure/cosmosdb/CosmosDbConstants.html#AUTOSCALE_MAX_THROUGHPUT) | The maximum autoscale throughput, in request units per second, after replaceDatabaseThroughput or replaceContainerThroughput. |  | Integer |

## Message Body

The message body at each side of the Azure CosmosDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `list` (`java.util.List<java.util.Map<String, Object>>`) | The items of one batch of the change feed: a List with a Map per item created or changed, with the system fields of Cosmos DB such as \_etag and \_lsn. |
| **Producer input** | `any` | 
The item for createItem, upsertItem and replaceItem: a Map or a POJO, which Jackson serializes, or the JSON of the item as text, bytes, a stream or a file, which is parsed into a Map. These operations write one item: a List, or JSON that is not an object, fails. The other operations do not use the body: the item id, the partition key and the query are options or headers.

-   With `operation=createItem`: `map`, `pojo`, `text`, `bytes`, `stream` or `file`
    
-   With `operation=upsertItem`: `map`, `pojo`, `text`, `bytes`, `stream` or `file`
    
-   With `operation=replaceItem`: `map`, `pojo`, `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `list` (`java.util.List<com.azure.cosmos.models.CosmosDatabaseProperties>`) | A List of the properties of the SDK for listDatabases, the default, and the list and query operations of databases and containers; the item as written for createItem, upsertItem and replaceItem, as a Map for a Map or JSON body and of the class of the POJO for a POJO, or no body with contentResponseOnWriteEnabled=false; the item as a Map for readItem, and a List of them for readAllItems and queryItems, whose elements are values for a SELECT VALUE query. The operations on databases, containers and throughput leave the body and set the response in headers.

-   With `operation=queryDatabases`: `list` (`java.util.List<com.azure.cosmos.models.CosmosDatabaseProperties>`)
    
-   With `operation=listContainers`: `list` (`java.util.List<com.azure.cosmos.models.CosmosContainerProperties>`)
    
-   With `operation=queryContainers`: `list` (`java.util.List<com.azure.cosmos.models.CosmosContainerProperties>`)
    
-   With `operation=createDatabase`: `unchanged`
    
-   With `operation=deleteDatabase`: `unchanged`
    
-   With `operation=createContainer`: `unchanged`
    
-   With `operation=deleteContainer`: `unchanged`
    
-   With `operation=replaceDatabaseThroughput`: `unchanged`
    
-   With `operation=replaceContainerThroughput`: `unchanged`
    
-   With `operation=createItem`: `map` or `pojo`
    
-   With `operation=upsertItem`: `map` or `pojo`
    
-   With `operation=replaceItem`: `map` or `pojo`
    
-   With `operation=readItem`: `map` (`java.util.Map<String, Object>`)
    
-   With `operation=readAllItems`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    
-   With `operation=queryItems`: `list`
    
-   With `operation=deleteItem`: `null`
    

Not known when `contentResponseOnWriteEnabled` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).