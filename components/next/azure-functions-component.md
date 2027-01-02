# Azure Functions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call a function in Azure Functions, and manage your function apps.

-   **Category**: Cloud, Serverless
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-functions.md)
-   **Secrets**: [`clientSecret`](#_endpoint_query_option_clientSecret), [`functionKey`](#_endpoint_query_option_functionKey), [`hostKey`](#_endpoint_query_option_hostKey), [`storageAccountConnectionString`](#_endpoint_query_option_storageAccountConnectionString) and [2 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure functions` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-functions</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-functions-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-functions` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (19) | [Message Body](#_generated_body)

## Example

This route calls the function `price`, and gets its answer:

**Java**

```java
from("direct:price")
    .setBody(simple("{ \"article\": \"${header.article}\" }"))
    .to("azure-functions:shop-tools/price")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <setBody>
    <simple>{ "article": "${header.article}" }</simple>
  </setBody>
  <to uri="azure-functions:shop-tools/price"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - setBody:
            expression:
              simple:
                expression: '{ "article": "${header.article}" }'
        - to:
            uri: azure-functions:shop-tools/price
        - log:
            message: "${body}"
```

After the colon, you have the name of the function app, and of the function. Camel sends the body to `https://shop-tools.azurewebsites.net/api/price`. The key of the function is in `application.properties`:

```properties
camel.component.azure-functions.function-key = {{env:PRICE_FUNCTION_KEY}}
```

Many new apps have an address with a random part and a region in it. Write the whole host name then, such as `azure-functions:shop-tools-a1b2c3d4e5.westeurope-01.azurewebsites.net/price`. It must end with `.azurewebsites.net`. For an address of your own, use the [HTTP](http-component.md) component, and send the key in the header `x-functions-key`.

The function must have an HTTP trigger. It can also have a route of its own, with more than one part, such as `azure-functions:shop-tools/products/42`.

## What Camel Sends

-   **The body** can be text, bytes, a stream or a file. Turn a `Map` or an object into JSON first, with `marshal`. Text is always sent in UTF-8.
    
-   **The method** is `POST`. Set `httpMethod=GET` or another one. `GET` and `DELETE` have no body.
    
-   **The type of the body** is `application/json`, or what the header `Content-Type` says.
    
-   **For more HTTP headers**, set the header `CamelAzureFunctionsHttpHeaders` with a `Map`. Other headers of the message are not sent.
    
-   **Camel waits** 60 seconds for the answer. For more, set `readTimeout`, in milliseconds.
    

## When the Function Fails

The body is the answer of the function, as text. `CamelAzureFunctionsStatusCode` is the HTTP status, and `CamelAzureFunctionsResponseHeaders` has the HTTP headers.

From the status 400 on, the step fails with an `HttpOperationFailedException`. It has the status and the answer, and your [error handler](../../manual/error-handler.md) can try again. To get the answer as the body in this case too, set `throwExceptionOnFailure=false`.

## Manage Function Apps

Camel can also change the function apps themselves. This route changes a setting of an app:

**Java**

```java
from("direct:newLimit")
    .setHeader("CamelAzureFunctionsAppSettings",
        constant(Map.of("ORDER_LIMIT", "500")))
    .to("azure-functions:shop-tools?operation=updateFunctionAppConfiguration");
```

**XML**

```xml
<route>
  <from uri="direct:newLimit"/>
  <setHeader name="CamelAzureFunctionsAppSettings">
    <groovy>["ORDER_LIMIT": "500"]</groovy>
  </setHeader>
  <to uri="azure-functions:shop-tools?operation=updateFunctionAppConfiguration"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:newLimit
      steps:
        - setHeader:
            name: CamelAzureFunctionsAppSettings
            expression:
              groovy:
                expression: '["ORDER_LIMIT": "500"]'
        - to:
            uri: azure-functions:shop-tools
            parameters:
              operation: updateFunctionAppConfiguration
```

For this, Camel must know where the app is:

```properties
camel.component.azure-functions.subscription-id = THE-SUBSCRIPTION-ID
camel.component.azure-functions.resource-group = shop
```

The other settings of the app stay as they are. Azure starts the app again after this.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAzureFunctionsOperation`. The names of all headers start with `CamelAzureFunctions`, which is left out here.

  
| Operation | What it does | Headers that it needs |
| --- | --- | --- |
| `invokeFunction` | Calls a function. This is the default |  |
| **Function apps** |
| `listFunctionApps` | Lists the apps in the resource group |  |
| `getFunctionApp` | Shows an app. `FunctionAppState` and `DefaultHostname` have its state and address afterwards |  |
| `createFunctionApp` | Creates an app. It is empty: your code comes from another tool | `Location`, `Runtime`, `StorageConnectionString` |
| `startFunctionApp`, `stopFunctionApp`, `restartFunctionApp` | Starts, stops or restarts an app |  |
| `deleteFunctionApp` | **Deletes an app with its functions** |  |
| **Functions** |
| `listFunctions` | Lists the functions of an app |  |
| `getFunction` | Shows the function that the endpoint names |  |
| `getFunctionKeys` | Gives the master key of the app. **Do not log it** |  |
| **Settings and tags** |
| `getFunctionAppConfiguration` | Reads the settings. **They can have secrets in them** |  |
| `updateFunctionAppConfiguration` | Adds or changes settings | `AppSettings` |
| `listTags` | Lists the tags of an app |  |
| `tagResource` | Adds or changes tags | `ResourceTags`, a `Map` |
| `untagResource` | Removes tags | `TagKeys`, a list |

## Login

**To call a function**, Camel sends the key of the function in `functionKey`, or the key of the whole app in `hostKey`. A function with the access level `anonymous` needs none. The option `credentialType` has no effect here.

**For all other operations**, Camel logs in the same way as the Azure command line. This is the default. It works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. Your user or the identity needs the role _Website Contributor_ for the resource group. To create an app, it also needs rights for the storage account.

For an application with a secret, set `clientId`, `clientSecret` and `tenantId`. See [Login](azure-summary.md#_login) on the Azure page for the details.

## Your Own Client

When there is exactly one `AppServiceManager` in the registry, Camel uses it for all operations except `invokeFunction`. See [Your Own Client](azure-summary.md#_your_own_client) on the Azure page.

You need this to try these operations with the local server, which you start with `camel infra run azure functions`. `invokeFunction` always calls Azure. To try a route with it, use a mock in its place, see [Testing](../../manual/testing.md).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Functions endpoint is configured using URI syntax:

```
azure-functions:functionApp/functionName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **functionApp** (producer) | **Required** The name of the function app. For invokeFunction, it can also be the full host name of the app, which must end with .azurewebsites.net, such as myapp-a1b2c3d4e5.westeurope-01.azurewebsites.net: use it for an app with a unique default host name. |  | String |
| **functionName** (producer) | The function within the function app. Required for the invokeFunction and getFunction operations. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The timeout in milliseconds to connect to the function app for invokeFunction. Must be greater than 0. | 30000 | int |
| **httpMethod** (producer) | The HTTP method of the invokeFunction request, such as GET, POST, PUT or DELETE. GET and DELETE send no body. | POST | String |
| **location** (producer) | The Azure region of the function app that createFunctionApp creates, such as eastus or westeurope. Required for createFunctionApp. |  | String |
| **operation** (producer) | 
The operation to perform. invokeFunction calls an HTTP-triggered function; the other operations manage the function app through Azure Resource Manager and need subscriptionId and resourceGroup. The CamelAzureFunctionsOperation header overrides it.

Enum values:

-   invokeFunction
    
-   listFunctionApps
    
-   getFunctionApp
    
-   createFunctionApp
    
-   deleteFunctionApp
    
-   startFunctionApp
    
-   stopFunctionApp
    
-   restartFunctionApp
    
-   listFunctions
    
-   getFunction
    
-   getFunctionKeys
    
-   getFunctionAppConfiguration
    
-   updateFunctionAppConfiguration
    
-   listTags
    
-   tagResource
    
-   untagResource
    





 | invokeFunction | FunctionsOperations |
| **readTimeout** (producer) | The timeout in milliseconds to wait for the response of the function for invokeFunction (the request timeout of the Java HTTP client): the exchange fails with an HttpTimeoutException when it elapses. Must be greater than 0. | 60000 | int |
| **runtime** (producer) | The language runtime of the function app that createFunctionApp creates: java, node, python or dotnet (case-insensitive), set as the FUNCTIONS\_WORKER\_RUNTIME app setting. Another value or no value sets no FUNCTIONS\_WORKER\_RUNTIME. |  | String |
| **runtimeVersion** (producer) | The runtime version of the function app that createFunctionApp creates, such as '~4'. Defaults to '~4'. | ~4 | String |
| **storageAccountConnectionString** (producer) | The connection string of the storage account of the function app that createFunctionApp creates. The account name is parsed from the connection string and used to look up the storage account via the Azure SDK; the connection string is then set as the AzureWebJobsStorage app setting. Required for createFunctionApp. |  | String |
| **throwExceptionOnFailure** (producer) | Option to disable throwing the HttpOperationFailedException when the function answers invokeFunction with an HTTP status of 400 or above. This allows you to get all responses regardless of the HTTP status code, with the status in the CamelAzureFunctionsStatusCode header. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **appServiceManager** (advanced) | **Autowired** The AppServiceManager that the management operations use, instead of one that the component creates from the subscriptionId, tenantId and credential options. |  | AppServiceManager |
| **clientId** (security) | The client ID of the Microsoft Entra application (service principal) that the management operations authenticate with. Used only when clientId, clientSecret and tenantId are all set and credentialType is AZURE\_IDENTITY or FUNCTION\_KEY. |  | String |
| **clientSecret** (security) | The client secret of the Microsoft Entra application (service principal) that the management operations authenticate with. Used only when clientId, clientSecret and tenantId are all set and credentialType is AZURE\_IDENTITY or FUNCTION\_KEY. |  | String |
| **credentialType** (security) | 

How the management operations authenticate to Azure. AZURE\_IDENTITY and FUNCTION\_KEY use the client secret credential when clientId, clientSecret and tenantId are all set, else DefaultAzureCredential; TOKEN\_CREDENTIAL uses the tokenCredential option. Not used when appServiceManager is set, nor by invokeFunction, which sends the functionKey or hostKey when one is set.

Enum values:

-   AZURE\_IDENTITY
    
-   FUNCTION\_KEY
    
-   TOKEN\_CREDENTIAL
    





 | AZURE\_IDENTITY | CredentialType |
| **functionKey** (security) | The function key that invokeFunction sends in the x-functions-key HTTP header. Takes precedence over hostKey. Not used by the management operations. |  | String |
| **hostKey** (security) | The host key of the function app that invokeFunction sends in the x-functions-key HTTP header when functionKey is not set. Not used by the management operations. |  | String |
| **resourceGroup** (security) | The name of the resource group of the function app, used by the management operations: listFunctionApps lists the function apps of this resource group. Required when the operation of the endpoint is a management operation (any operation other than invokeFunction). |  | String |
| **subscriptionId** (security) | The ID of the Azure subscription of the function app, used by the management operations. Required when the operation of the endpoint is a management operation (any operation other than invokeFunction), unless appServiceManager is set. |  | String |
| **tenantId** (security) | The Microsoft Entra tenant ID of the management operations: used with clientId and clientSecret, and as the tenant of the Azure profile of the management client. |  | String |
| **tokenCredential** (security) | **Autowired** The TokenCredential that the management operations authenticate with when credentialType is TOKEN\_CREDENTIAL. |  | TokenCredential |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-functions.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The component configuration. |  | FunctionsConfiguration |
| **connectionTimeout** (producer) | The timeout in milliseconds to connect to the function app for invokeFunction. Must be greater than 0. | 30000 | int |
| **httpMethod** (producer) | The HTTP method of the invokeFunction request, such as GET, POST, PUT or DELETE. GET and DELETE send no body. | POST | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **location** (producer) | The Azure region of the function app that createFunctionApp creates, such as eastus or westeurope. Required for createFunctionApp. |  | String |
| **operation** (producer) | 
The operation to perform. invokeFunction calls an HTTP-triggered function; the other operations manage the function app through Azure Resource Manager and need subscriptionId and resourceGroup. The CamelAzureFunctionsOperation header overrides it.

Enum values:

-   invokeFunction
    
-   listFunctionApps
    
-   getFunctionApp
    
-   createFunctionApp
    
-   deleteFunctionApp
    
-   startFunctionApp
    
-   stopFunctionApp
    
-   restartFunctionApp
    
-   listFunctions
    
-   getFunction
    
-   getFunctionKeys
    
-   getFunctionAppConfiguration
    
-   updateFunctionAppConfiguration
    
-   listTags
    
-   tagResource
    
-   untagResource
    





 | invokeFunction | FunctionsOperations |
| **readTimeout** (producer) | The timeout in milliseconds to wait for the response of the function for invokeFunction (the request timeout of the Java HTTP client): the exchange fails with an HttpTimeoutException when it elapses. Must be greater than 0. | 60000 | int |
| **runtime** (producer) | The language runtime of the function app that createFunctionApp creates: java, node, python or dotnet (case-insensitive), set as the FUNCTIONS\_WORKER\_RUNTIME app setting. Another value or no value sets no FUNCTIONS\_WORKER\_RUNTIME. |  | String |
| **runtimeVersion** (producer) | The runtime version of the function app that createFunctionApp creates, such as '~4'. Defaults to '~4'. | ~4 | String |
| **storageAccountConnectionString** (producer) | The connection string of the storage account of the function app that createFunctionApp creates. The account name is parsed from the connection string and used to look up the storage account via the Azure SDK; the connection string is then set as the AzureWebJobsStorage app setting. Required for createFunctionApp. |  | String |
| **throwExceptionOnFailure** (producer) | Option to disable throwing the HttpOperationFailedException when the function answers invokeFunction with an HTTP status of 400 or above. This allows you to get all responses regardless of the HTTP status code, with the status in the CamelAzureFunctionsStatusCode header. | true | boolean |
| **appServiceManager** (advanced) | **Autowired** The AppServiceManager that the management operations use, instead of one that the component creates from the subscriptionId, tenantId and credential options. |  | AppServiceManager |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientId** (security) | The client ID of the Microsoft Entra application (service principal) that the management operations authenticate with. Used only when clientId, clientSecret and tenantId are all set and credentialType is AZURE\_IDENTITY or FUNCTION\_KEY. |  | String |
| **clientSecret** (security) | The client secret of the Microsoft Entra application (service principal) that the management operations authenticate with. Used only when clientId, clientSecret and tenantId are all set and credentialType is AZURE\_IDENTITY or FUNCTION\_KEY. |  | String |
| **credentialType** (security) | 

How the management operations authenticate to Azure. AZURE\_IDENTITY and FUNCTION\_KEY use the client secret credential when clientId, clientSecret and tenantId are all set, else DefaultAzureCredential; TOKEN\_CREDENTIAL uses the tokenCredential option. Not used when appServiceManager is set, nor by invokeFunction, which sends the functionKey or hostKey when one is set.

Enum values:

-   AZURE\_IDENTITY
    
-   FUNCTION\_KEY
    
-   TOKEN\_CREDENTIAL
    





 | AZURE\_IDENTITY | CredentialType |
| **functionKey** (security) | The function key that invokeFunction sends in the x-functions-key HTTP header. Takes precedence over hostKey. Not used by the management operations. |  | String |
| **hostKey** (security) | The host key of the function app that invokeFunction sends in the x-functions-key HTTP header when functionKey is not set. Not used by the management operations. |  | String |
| **resourceGroup** (security) | The name of the resource group of the function app, used by the management operations: listFunctionApps lists the function apps of this resource group. Required when the operation of the endpoint is a management operation (any operation other than invokeFunction). |  | String |
| **subscriptionId** (security) | The ID of the Azure subscription of the function app, used by the management operations. Required when the operation of the endpoint is a management operation (any operation other than invokeFunction), unless appServiceManager is set. |  | String |
| **tenantId** (security) | The Microsoft Entra tenant ID of the management operations: used with clientId and clientSecret, and as the tenant of the Azure profile of the management client. |  | String |
| **tokenCredential** (security) | **Autowired** The TokenCredential that the management operations authenticate with when credentialType is TOKEN\_CREDENTIAL. |  | TokenCredential |

## Message Headers

The Azure Functions component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureFunctionsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#OPERATION) | 
The operation to perform. Overrides the operation in the endpoint.

Enum values:

-   invokeFunction
    
-   listFunctionApps
    
-   getFunctionApp
    
-   createFunctionApp
    
-   deleteFunctionApp
    
-   startFunctionApp
    
-   stopFunctionApp
    
-   restartFunctionApp
    
-   listFunctions
    
-   getFunction
    
-   getFunctionKeys
    
-   getFunctionAppConfiguration
    
-   updateFunctionAppConfiguration
    
-   listTags
    
-   tagResource
    
-   untagResource
    





 |  | FunctionsOperations |
| **CamelAzureFunctionsFunctionApp** (producer) Constant: [`FUNCTION_APP`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#FUNCTION_APP) | The name of the function app, or for invokeFunction also its full host name that ends with .azurewebsites.net. Overrides the function app of the endpoint. |  | String |
| **CamelAzureFunctionsFunctionName** (producer) Constant: [`FUNCTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#FUNCTION_NAME) | The function within the function app. Overrides the function name of the endpoint. |  | String |
| **CamelAzureFunctionsResourceGroup** (producer) Constant: [`RESOURCE_GROUP`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RESOURCE_GROUP) | The name of the resource group of the function app. Overrides the resourceGroup option. |  | String |
| **CamelAzureFunctionsHttpMethod** (producer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#HTTP_METHOD) | The HTTP method of the invokeFunction request. Overrides the httpMethod option. |  | String |
| **CamelAzureFunctionsHttpHeaders** (producer) Constant: [`HTTP_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#HTTP_HEADERS) | The HTTP headers to send with the invokeFunction request, as a Map of header names to values. |  | Map |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#CONTENT_TYPE) | The content type of the body that invokeFunction sends. Used when the request has a body and the CamelAzureFunctionsHttpHeaders map sets no Content-Type; when neither sets one, application/json is sent. |  | String |
| **CamelAzureFunctionsStatusCode** (producer) Constant: [`STATUS_CODE`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#STATUS_CODE) | The HTTP status code of the response of invokeFunction. |  | Integer |
| **CamelAzureFunctionsResponseHeaders** (producer) Constant: [`RESPONSE_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RESPONSE_HEADERS) | The HTTP headers of the response of invokeFunction. |  | Map |
| **CamelAzureFunctionsFunctionAppState** (producer) Constant: [`FUNCTION_APP_STATE`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#FUNCTION_APP_STATE) | The state of the function app, such as Running or Stopped. Set by getFunctionApp, startFunctionApp, stopFunctionApp and restartFunctionApp. |  | String |
| **CamelAzureFunctionsResourceId** (producer) Constant: [`RESOURCE_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RESOURCE_ID) | The Azure resource ID of the function app. Set by getFunctionApp and createFunctionApp. |  | String |
| **CamelAzureFunctionsDefaultHostname** (producer) Constant: [`DEFAULT_HOSTNAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#DEFAULT_HOSTNAME) | The default host name of the function app. Set by getFunctionApp and createFunctionApp. |  | String |
| **CamelAzureFunctionsAppSettings** (producer) Constant: [`APP_SETTINGS`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#APP_SETTINGS) | The app settings that updateFunctionAppConfiguration adds or changes, as a Map of names to values. Required for updateFunctionAppConfiguration. |  | Map |
| **CamelAzureFunctionsResourceTags** (producer) Constant: [`RESOURCE_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RESOURCE_TAGS) | The tags that tagResource adds to the function app or changes, as a Map of names to values. Required for tagResource. |  | Map |
| **CamelAzureFunctionsTagKeys** (producer) Constant: [`TAG_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#TAG_KEYS) | The names of the tags that untagResource removes from the function app. Required for untagResource. |  | List |
| **CamelAzureFunctionsLocation** (producer) Constant: [`LOCATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#LOCATION) | The Azure region of the function app that createFunctionApp creates. Overrides the location option. |  | String |
| **CamelAzureFunctionsRuntime** (producer) Constant: [`RUNTIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RUNTIME) | The language runtime of the function app that createFunctionApp creates. Overrides the runtime option. |  | String |
| **CamelAzureFunctionsRuntimeVersion** (producer) Constant: [`RUNTIME_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#RUNTIME_VERSION) | The runtime version of the function app that createFunctionApp creates. Overrides the runtimeVersion option. |  | String |
| **CamelAzureFunctionsStorageConnectionString** (producer) Constant: [`STORAGE_CONNECTION_STRING`](https://javadoc.io/doc/org.apache.camel/camel-azure-functions/latest/org/apache/camel/component/azure/functions/FunctionsConstants.html#STORAGE_CONNECTION_STRING) | The connection string of the storage account of the function app that createFunctionApp creates. Overrides the storageAccountConnectionString option. |  | String |

## Message Body

The message body at each side of the Azure Functions component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `value`, `bytes`, `stream`, `file` or `null` | 
The request body of invokeFunction, the default: text, a number or a boolean is sent as text (UTF-8), and bytes, a stream or a file as their content. A Map or a POJO is not marshalled: marshal it to JSON first, as a body that does not convert to bytes fails. The Content-Type is the one the CamelAzureFunctionsHttpHeaders header sets, else the Content-Type header of the message, else application/json. GET and DELETE send no body. The management operations do not use the body: they take their input from headers, such as the app settings and the tags.

-   With `operation=listFunctionApps`: `any`
    
-   With `operation=getFunctionApp`: `any`
    
-   With `operation=createFunctionApp`: `any`
    
-   With `operation=deleteFunctionApp`: `any`
    
-   With `operation=startFunctionApp`: `any`
    
-   With `operation=stopFunctionApp`: `any`
    
-   With `operation=restartFunctionApp`: `any`
    
-   With `operation=listFunctions`: `any`
    
-   With `operation=getFunction`: `any`
    
-   With `operation=getFunctionKeys`: `any`
    
-   With `operation=getFunctionAppConfiguration`: `any`
    
-   With `operation=updateFunctionAppConfiguration`: `any`
    
-   With `operation=listTags`: `any`
    
-   With `operation=tagResource`: `any`
    
-   With `operation=untagResource`: `any`
    





 |
| **Producer output** | `text` (`java.lang.String`) | 

The response body of the function as text for invokeFunction, the default, with the status in the CamelAzureFunctionsStatusCode header. A status of 400 or above fails the exchange with an HttpOperationFailedException, unless throwExceptionOnFailure=false, which keeps the response as text. A List of Maps that describe the function apps or the functions for the list operations, a Map for the get and create operations, the settings or the tags as a Map, and true for delete, start, stop and restart.

-   With `operation=listFunctionApps`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    
-   With `operation=getFunctionApp`: `map` (`java.util.Map<String, Object>`)
    
-   With `operation=createFunctionApp`: `map` (`java.util.Map<String, Object>`)
    
-   With `operation=deleteFunctionApp`: `value` (`java.lang.Boolean`)
    
-   With `operation=startFunctionApp`: `value` (`java.lang.Boolean`)
    
-   With `operation=stopFunctionApp`: `value` (`java.lang.Boolean`)
    
-   With `operation=restartFunctionApp`: `value` (`java.lang.Boolean`)
    
-   With `operation=listFunctions`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    
-   With `operation=getFunction`: `map` (`java.util.Map<String, Object>`)
    
-   With `operation=getFunctionKeys`: `map` (`java.util.Map<String, Object>`)
    
-   With `operation=getFunctionAppConfiguration`: `map` (`java.util.Map<String, String>`)
    
-   With `operation=updateFunctionAppConfiguration`: `map` (`java.util.Map<String, String>`)
    
-   With `operation=listTags`: `map` (`java.util.Map<String, String>`)
    
-   With `operation=tagResource`: `map` (`java.util.Map<String, String>`)
    
-   With `operation=untagResource`: `map` (`java.util.Map<String, String>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).