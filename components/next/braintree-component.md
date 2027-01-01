# Braintree

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Braintree component provides access to [Braintree Payments](https://www.braintreepayments.com/) through their [Java SDK](https://developers.braintreepayments.com/start/hello-server/java).

All client applications need API credential to process payments. To use camel-braintree with your account, you’ll need to create a new [Sandbox](https://www.braintreepayments.com/get-started) or [Production](https://www.braintreepayments.com/signup) account.

-   **Category**: SaaS, Finance
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/braintree.md), [Quarkus](../../camel-quarkus/next/reference/extensions/braintree.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`privateKey`](#_endpoint_query_option_privateKey), [`publicKey`](#_endpoint_query_option_publicKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-braintree</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-braintree-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-braintree</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-braintree` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (15) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details.

## Braintree gateways

Each endpoint calls Braintree through a gateway of the Braintree Java SDK, created from the endpoint options: `accessToken`, or `environment`, `merchantId`, `publicKey` and `privateKey`, together with the proxy, read timeout and logging options. Endpoints share a gateway only when all these options are the same. The gateways are created again when the component is restarted.

## Examples

**Java**

```java
from("direct://GENERATE")
    .to("braintree://clientToken/generate");
```

**XML**

```xml
<route>
  <from uri="direct://GENERATE"/>
  <to uri="braintree://clientToken/generate"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:GENERATE
      steps:
        - to:
            uri: braintree:clientToken/generate
```

## More Information

For more information on the endpoints and options see Braintree references at [https://developers.braintreepayments.com/reference/overview](https://developers.braintreepayments.com/reference/overview)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Braintree endpoint is configured using URI syntax:

```
braintree:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (producer) | 
**Required** The Braintree API to use, such as transaction, customer or paymentMethod. Each API is a gateway of the Braintree Java SDK, for example transaction is the TransactionGateway.

Enum values:

-   ADD\_ON
    
-   ADDRESS
    
-   CLIENT\_TOKEN
    
-   CREDIT\_CARD\_VERIFICATION
    
-   CUSTOMER
    
-   DISCOUNT
    
-   DISPUTE
    
-   DOCUMENT\_UPLOAD
    
-   MERCHANT\_ACCOUNT
    
-   PAYMENT\_METHOD
    
-   PAYMENT\_METHOD\_NONCE
    
-   OAUTH
    
-   PLAN
    
-   REPORT
    
-   SETTLEMENT\_BATCH\_SUMMARY
    
-   SUBSCRIPTION
    
-   TRANSACTION
    
-   US\_BANK\_ACCOUNT
    
-   WEBHOOK\_NOTIFICATION
    





 |  | BraintreeApiName |
| **methodName** (producer) | 

**Required** The method of the selected API to call, such as sale or find for the transaction API.

Enum values:

-   accept
    
-   addFileEvidence
    
-   addTextEvidence
    
-   adjustAuthorization
    
-   all
    
-   cancel
    
-   cancelRelease
    
-   cloneTransaction
    
-   connectUrl
    
-   create
    
-   createForCurrency
    
-   createTokenFromCode
    
-   createTokenFromRefreshToken
    
-   credit
    
-   delete
    
-   fetchMerchantAccounts
    
-   finalize
    
-   find
    
-   generate
    
-   grant
    
-   packageTracking
    
-   parse
    
-   parseWithoutSignatureVerification
    
-   refund
    
-   releaseFromEscrow
    
-   removeEvidence
    
-   retryCharge
    
-   reverse
    
-   revoke
    
-   revokeAccessToken
    
-   sale
    
-   search
    
-   submitForPartialSettlement
    
-   submitForSettlement
    
-   transactionLevelFees
    
-   update
    
-   updateCustomFields
    
-   updateDetails
    
-   verify
    
-   voidTransaction
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **environment** (producer) | The Braintree environment to connect to: sandbox for testing or production (development is for Braintree internal development). Not case-sensitive. Required unless accessToken is set; with an access token the environment is taken from the token. |  | String |
| **inBody** (producer) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **merchantId** (producer) | The merchant ID of the Braintree account, used together with publicKey and privateKey. Required unless accessToken is set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **httpReadTimeout** (advanced) | The read timeout of the HTTP calls to Braintree, in milliseconds. When not set or 0, the Braintree SDK uses 60000 (60 seconds). |  | Integer |
| **httpLogLevel** (logging) | 
The java.util.logging level of the logger of the HTTP calls to Braintree. At INFO the Braintree SDK logs the method and URL of each call, at FINE also the status code and the request and response bodies, with the CVV and the middle digits of card numbers masked. When not set, the level is not changed (the SDK sets its Braintree logger to INFO).

Enum values:

-   OFF
    
-   SEVERE
    
-   WARNING
    
-   INFO
    
-   CONFIG
    
-   FINE
    
-   FINER
    
-   FINEST
    
-   ALL
    





 |  | String |
| **httpLogName** (logging) | The name of the java.util.logging logger for the HTTP calls to Braintree. Braintree is the logger of the Braintree SDK. The SDK keeps one logger for all gateways in the JVM, so the gateway created last decides which logger is used. | Braintree | String |
| **logHandlerEnabled** (logging) | Whether to add a handler to the logger of the HTTP calls that forwards its records to SLF4J. Set it to false when a java.util.logging to SLF4J bridge is already installed, otherwise each record is logged twice. The handlers that were on the logger are always removed. | true | boolean |
| **proxyHost** (proxy) | The host name of the HTTP proxy to use for the calls to Braintree. Used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy to use for the calls to Braintree. Used only when proxyHost is set too. |  | Integer |
| **accessToken** (security) | The OAuth access token that a merchant granted to process transactions on its behalf. When set, it is used instead of merchantId, publicKey and privateKey, and the environment and merchant ID are taken from the token. |  | String |
| **privateKey** (security) | The private key of the Braintree API key, used together with merchantId and publicKey. Required unless accessToken is set. |  | String |
| **publicKey** (security) | The public key of the Braintree API key, used together with merchantId and privateKey. Required unless accessToken is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.braintree.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | Component configuration. |  | BraintreeConfiguration |

## API Parameters (19 APIs)

The Braintree endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
braintree:apiName/methodName
```

There are 19 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**addOn**](#_api_addOn) | Producer | Lists the add-ons of the subscription plans |
| [**address**](#_api_address) | Producer | Provides methods to create, delete, find, and update Address objects |
| [**clientToken**](#_api_clientToken) | Producer | Generates client tokens, which are used to authenticate requests made directly on behalf of merchants This class does not need to be instantiated directly |
| [**creditCardVerification**](#_api_creditCardVerification) | Producer | Provides methods to create, find and search credit card verifications |
| [**customer**](#_api_customer) | Producer | Provides methods to create, delete, find, and update Customer objects |
| [**discount**](#_api_discount) | Producer | Lists the discounts of the subscription plans |
| [**dispute**](#_api_dispute) | Producer | Provides methods to interact with Dispute objects |
| [**documentUpload**](#_api_documentUpload) | Producer | API to upload evidence documents |
| [**merchantAccount**](#_api_merchantAccount) | Producer | Provides methods to create a merchant account for a currency, find a merchant account and list the merchant accounts |
| [**oauth**](#_api_oauth) | Producer | Provides methods to build the OAuth connect URL and to create and revoke OAuth access tokens |
| [**paymentMethod**](#_api_paymentMethod) | Producer | Provides methods to create, delete, find, update, grant and revoke payment methods |
| [**paymentMethodNonce**](#_api_paymentMethodNonce) | Producer | Provides methods to create and find payment method nonces |
| [**plan**](#_api_plan) | Producer | Provides methods to create, find, update and list subscription plans |
| [**report**](#_api_report) | Producer | Provides methods to interact with reports |
| [**settlementBatchSummary**](#_api_settlementBatchSummary) | Producer | Generates the settlement batch summary of a settlement date |
| [**subscription**](#_api_subscription) | Producer | Provides methods to interact with Subscriptions |
| [**transaction**](#_api_transaction) | Producer | Provides methods to interact with Transactions |
| [**usBankAccount**](#_api_usBankAccount) | Producer | Provides methods to find a US bank account and to create a sale transaction with it |
| [**webhookNotification**](#_api_webhookNotification) | Producer | Parses webhook notifications and answers webhook verification challenges |

Each API is documented in the following sections to come.

### API: addOn

**Only producer is supported**

The addOn API is defined in the syntax as follows:

```none
braintree:addOn/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**all**](#_api_addOn_method_all) |  | Lists all the add-ons of the subscription plans |

#### Method all

Signatures:

-   java.util.List<com.braintreegateway.AddOn> all();
    

The braintree/all API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: address

**Only producer is supported**

The address API is defined in the syntax as follows:

```none
braintree:address/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_address_method_create) |  | Creates an Address for a Customer |
| [**delete**](#_api_address_method_delete) |  | Deletes a Customer’s Address |
| [**find**](#_api_address_method_find) |  | Finds a Customer’s Address |
| [**update**](#_api_address_method_update) |  | Updates a Customer’s Address |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Address> create(String customerId, com.braintreegateway.AddressRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **customerId** | The id of the Customer | String |
| **request** | The request with the attributes of the address, such as the street address, the locality and the postal code | AddressRequest |

#### Method delete

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Address> delete(String customerId, String id);
    

The braintree/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **customerId** | The id of the Customer | String |
| **id** | The id of the Address to delete | String |

#### Method find

Signatures:

-   com.braintreegateway.Address find(String customerId, String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **customerId** | The id of the Customer | String |
| **id** | The id of the Address | String |

#### Method update

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Address> update(String customerId, String id, com.braintreegateway.AddressRequest request);
    

The braintree/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **customerId** | The id of the Customer | String |
| **id** | The id of the Address | String |
| **request** | The request with the attributes of the address to update | AddressRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: clientToken

**Only producer is supported**

The clientToken API is defined in the syntax as follows:

```none
braintree:clientToken/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**generate**](#_api_clientToken_method_generate) |  | Generates a client token, which a client SDK uses to authenticate with Braintree |

#### Method generate

Signatures:

-   String generate();
    
-   String generate(com.braintreegateway.ClientTokenRequest request);
    

The braintree/generate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the options of the client token, such as the customer ID, the merchant account ID and the version; when not set, a client token without options is generated | ClientTokenRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: creditCardVerification

**Only producer is supported**

The creditCardVerification API is defined in the syntax as follows:

```none
braintree:creditCardVerification/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_creditCardVerification_method_create) |  | Verifies a credit card without storing it in the Vault |
| [**find**](#_api_creditCardVerification_method_find) |  | Finds a credit card verification by ID |
| [**search**](#_api_creditCardVerification_method_search) |  | Finds the credit card verifications that match the query |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.CreditCardVerification> create(com.braintreegateway.CreditCardVerificationRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the credit card or the payment method nonce to verify and the options of the verification | CreditCardVerificationRequest |

#### Method find

Signatures:

-   com.braintreegateway.CreditCardVerification find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the credit card verification | String |

#### Method search

Signatures:

-   com.braintreegateway.ResourceCollection<com.braintreegateway.CreditCardVerification> search(com.braintreegateway.CreditCardVerificationSearchRequest query);
    

The braintree/search API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **query** | The search query of the credit card verifications | CreditCardVerificationSearchRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: customer

**Only producer is supported**

The customer API is defined in the syntax as follows:

```none
braintree:customer/methodName?[parameters]
```

The 6 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**all**](#_api_customer_method_all) |  | Finds all customers; the returned ResourceCollection fetches the customers in pages while it is iterated |
| [**create**](#_api_customer_method_create) |  | Creates a Customer |
| [**delete**](#_api_customer_method_delete) |  | Deletes a Customer by id |
| [**find**](#_api_customer_method_find) |  | Finds a Customer by id |
| [**search**](#_api_customer_method_search) |  | Finds the customers that match the query; the returned ResourceCollection fetches them in pages while it is iterated |
| [**update**](#_api_customer_method_update) |  | Updates a Customer |

#### Method all

Signatures:

-   com.braintreegateway.ResourceCollection<com.braintreegateway.Customer> all();
    

The braintree/all API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Customer> create(com.braintreegateway.CustomerRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the attributes of the customer, such as the name, the email and optionally a payment method nonce | CustomerRequest |

#### Method delete

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Customer> delete(String id);
    

The braintree/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the Customer | String |

#### Method find

Signatures:

-   com.braintreegateway.Customer find(String id);
    
-   com.braintreegateway.Customer find(String id, String associationFilterId);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **associationFilterId** | The association filter ID that leaves associated data out of the customer: f8124ed8 excludes the subscriptions, 353f78cc the addresses, custom fields, payment methods and subscriptions | String |
| **id** | The id of the Customer | String |

#### Method search

Signatures:

-   com.braintreegateway.ResourceCollection<com.braintreegateway.Customer> search(com.braintreegateway.CustomerSearchRequest query);
    

The braintree/search API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **query** | The search query of the customers | CustomerSearchRequest |

#### Method update

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Customer> update(String id, com.braintreegateway.CustomerRequest request);
    

The braintree/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the Customer | String |
| **request** | The request with the attributes of the customer to update | CustomerRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: discount

**Only producer is supported**

The discount API is defined in the syntax as follows:

```none
braintree:discount/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**all**](#_api_discount_method_all) |  | Lists all the discounts of the subscription plans |

#### Method all

Signatures:

-   java.util.List<com.braintreegateway.Discount> all();
    

The braintree/all API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: dispute

**Only producer is supported**

The dispute API is defined in the syntax as follows:

```none
braintree:dispute/methodName?[parameters]
```

The 7 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**accept**](#_api_dispute_method_accept) |  | Accepts an open dispute, so the merchant does not contest it |
| [**addFileEvidence**](#_api_dispute_method_addFileEvidence) |  | Adds a document uploaded with the documentUpload API as evidence to a dispute |
| [**addTextEvidence**](#_api_dispute_method_addTextEvidence) |  | Adds text evidence to a dispute |
| [**finalize**](#_api_dispute_method_finalize) |  | Finalizes an open dispute, which submits its evidence to the banks |
| [**find**](#_api_dispute_method_find) |  | Finds a dispute by ID |
| [**removeEvidence**](#_api_dispute_method_removeEvidence) |  | Removes evidence from a dispute |
| [**search**](#_api_dispute_method_search) |  | Finds the disputes that match the query; the returned PaginatedCollection fetches them in pages while it is iterated |

#### Method accept

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Dispute> accept(String id);
    

The braintree/accept API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the dispute to accept | String |

#### Method addFileEvidence

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.DisputeEvidence> addFileEvidence(String disputeId, String documentId);
    
-   com.braintreegateway.Result<com.braintreegateway.DisputeEvidence> addFileEvidence(String disputeId, com.braintreegateway.FileEvidenceRequest fileEvidenceRequest);
    

The braintree/addFileEvidence API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **disputeId** | The ID of the dispute to add the file evidence to | String |
| **documentId** | The ID of the document uploaded with the documentUpload API | String |
| **fileEvidenceRequest** | The request with the ID of the uploaded document and the category of the evidence | FileEvidenceRequest |

#### Method addTextEvidence

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.DisputeEvidence> addTextEvidence(String id, String content);
    
-   com.braintreegateway.Result<com.braintreegateway.DisputeEvidence> addTextEvidence(String id, com.braintreegateway.TextEvidenceRequest textEvidenceRequest);
    

The braintree/addTextEvidence API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The content of the text evidence for the dispute | String |
| **id** | The ID of the dispute to add the text evidence to | String |
| **textEvidenceRequest** | The request with the content, the category and the sequence number of the text evidence | TextEvidenceRequest |

#### Method finalize

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Dispute> finalize(String id);
    

The braintree/finalize API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the dispute to finalize | String |

#### Method find

Signatures:

-   com.braintreegateway.Dispute find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the dispute | String |

#### Method removeEvidence

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Dispute> removeEvidence(String disputeId, String evidenceId);
    

The braintree/removeEvidence API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **disputeId** | The ID of the dispute to remove the evidence from | String |
| **evidenceId** | The ID of the evidence to remove | String |

#### Method search

Signatures:

-   com.braintreegateway.PaginatedCollection<com.braintreegateway.Dispute> search(com.braintreegateway.DisputeSearchRequest query);
    

The braintree/search API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **query** | The search query of the disputes | DisputeSearchRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: documentUpload

**Only producer is supported**

The documentUpload API is defined in the syntax as follows:

```none
braintree:documentUpload/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_documentUpload_method_create) |  | Uploads a document to use as evidence of a dispute |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.DocumentUpload> create(com.braintreegateway.DocumentUploadRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the kind of the document (evidence\_document) and the file to upload | DocumentUploadRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: merchantAccount

**Only producer is supported**

The merchantAccount API is defined in the syntax as follows:

```none
braintree:merchantAccount/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**all**](#_api_merchantAccount_method_all) |  | Lists all the merchant accounts of the merchant, fetching the pages as needed |
| [**createForCurrency**](#_api_merchantAccount_method_createForCurrency) |  | Creates a merchant account for a currency; only for merchants using Braintree Auth |
| [**fetchMerchantAccounts**](#_api_merchantAccount_method_fetchMerchantAccounts) |  | Gets one page of the merchant accounts of the merchant |
| [**find**](#_api_merchantAccount_method_find) |  | Finds a merchant account by ID |

#### Method all

Signatures:

-   com.braintreegateway.PaginatedCollection<com.braintreegateway.MerchantAccount> all();
    

The braintree/all API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method createForCurrency

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.MerchantAccount> createForCurrency(com.braintreegateway.MerchantAccountCreateForCurrencyRequest currencyRequest);
    

The braintree/createForCurrency API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **currencyRequest** | The request with the currency (ISO 4217 code) and the ID of the new merchant account | MerchantAccountCreateForCurrencyRequest |

#### Method fetchMerchantAccounts

Signatures:

-   com.braintreegateway.PaginatedResult<com.braintreegateway.MerchantAccount> fetchMerchantAccounts(int page);
    

The braintree/fetchMerchantAccounts API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **page** | The number of the page to get, starting at 1 | Integer |

#### Method find

Signatures:

-   com.braintreegateway.MerchantAccount find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the merchant account | String |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: oauth

**Only producer is supported**

The oauth API is defined in the syntax as follows:

```none
braintree:oauth/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**connectUrl**](#_api_oauth_method_connectUrl) |  | Builds the URL of the Braintree OAuth connect page, where a merchant grants access to the application; it needs the OAuth client ID, which the component cannot configure today, so the URL has no client ID |
| [**createTokenFromCode**](#_api_oauth_method_createTokenFromCode) |  | Exchanges an OAuth authorization code for an access token and a refresh token; it needs the OAuth client ID and client secret, which the component cannot configure today, so the call fails |
| [**createTokenFromRefreshToken**](#_api_oauth_method_createTokenFromRefreshToken) |  | Creates a new OAuth access token from a refresh token; it needs the OAuth client ID and client secret, which the component cannot configure today, so the call fails |
| [**revokeAccessToken**](#_api_oauth_method_revokeAccessToken) |  | Revokes an OAuth access token; it needs the OAuth client ID and client secret, which the component cannot configure today, so the call fails |

#### Method connectUrl

Signatures:

-   String connectUrl(com.braintreegateway.OAuthConnectUrlRequest connectRequest);
    

The braintree/connectUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **connectRequest** | The request with the parameters of the connect URL, such as the redirect URI, the scope and the state | OAuthConnectUrlRequest |

#### Method createTokenFromCode

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.OAuthCredentials> createTokenFromCode(com.braintreegateway.OAuthCredentialsRequest request);
    

The braintree/createTokenFromCode API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the authorization code that Braintree returned to the redirect URI, and optionally the scope | OAuthCredentialsRequest |

#### Method createTokenFromRefreshToken

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.OAuthCredentials> createTokenFromRefreshToken(com.braintreegateway.OAuthCredentialsRequest request);
    

The braintree/createTokenFromRefreshToken API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the refresh token, and optionally the scope | OAuthCredentialsRequest |

#### Method revokeAccessToken

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.OAuthResult> revokeAccessToken(String accessToken);
    

The braintree/revokeAccessToken API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **accessToken** | The OAuth access token to revoke | String |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: paymentMethod

**Only producer is supported**

The paymentMethod API is defined in the syntax as follows:

```none
braintree:paymentMethod/methodName?[parameters]
```

The 6 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_paymentMethod_method_create) |  | Creates a payment method in the Vault, usually from a payment method nonce |
| [**delete**](#_api_paymentMethod_method_delete) |  | Deletes a payment method from the Vault; the subscriptions of the payment method are canceled |
| [**find**](#_api_paymentMethod_method_find) |  | Finds a payment method by its token |
| [**grant**](#_api_paymentMethod_method_grant) |  | Grants another merchant access to a payment method and returns a payment method nonce for that merchant |
| [**revoke**](#_api_paymentMethod_method_revoke) |  | Revokes the grant of a payment method to another merchant |
| [**update**](#_api_paymentMethod_method_update) |  | Updates a payment method |

#### Method create

Signatures:

-   com.braintreegateway.Result<? extends com.braintreegateway.PaymentMethod> create(com.braintreegateway.PaymentMethodRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the customer ID, the payment method nonce and the options of the payment method | PaymentMethodRequest |

#### Method delete

Signatures:

-   com.braintreegateway.Result<? extends com.braintreegateway.PaymentMethod> delete(String token);
    
-   com.braintreegateway.Result<? extends com.braintreegateway.PaymentMethod> delete(String token, com.braintreegateway.PaymentMethodDeleteRequest deleteRequest);
    

The braintree/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **deleteRequest** | The delete options: revokeAllGrants also revokes the grants of the payment method to other merchants (default false) | PaymentMethodDeleteRequest |
| **token** | The token of the payment method | String |

#### Method find

Signatures:

-   com.braintreegateway.PaymentMethod find(String token);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **token** | The token of the payment method | String |

#### Method grant

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.PaymentMethodNonce> grant(String token);
    
-   com.braintreegateway.Result<com.braintreegateway.PaymentMethodNonce> grant(String token, com.braintreegateway.PaymentMethodGrantRequest grantRequest);
    

The braintree/grant API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **grantRequest** | The grant options, such as allowVaulting, includeBillingPostalCode and revokeAfter | PaymentMethodGrantRequest |
| **token** | The token of the payment method | String |

#### Method revoke

Signatures:

-   com.braintreegateway.Result<? extends com.braintreegateway.PaymentMethod> revoke(String token);
    

The braintree/revoke API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **token** | The token of the payment method | String |

#### Method update

Signatures:

-   com.braintreegateway.Result<? extends com.braintreegateway.PaymentMethod> update(String token, com.braintreegateway.PaymentMethodRequest request);
    

The braintree/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the attributes of the payment method to update | PaymentMethodRequest |
| **token** | The token of the payment method | String |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: paymentMethodNonce

**Only producer is supported**

The paymentMethodNonce API is defined in the syntax as follows:

```none
braintree:paymentMethodNonce/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_paymentMethodNonce_method_create) |  | Creates a payment method nonce from a payment method in the Vault |
| [**find**](#_api_paymentMethodNonce_method_find) |  | Finds a payment method nonce |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.PaymentMethodNonce> create(String paymentMethodToken);
    
-   com.braintreegateway.Result<com.braintreegateway.PaymentMethodNonce> create(com.braintreegateway.PaymentMethodNonceRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **paymentMethodToken** | The token of the payment method to create the nonce for | String |
| **request** | The request with the payment method token, and optionally the merchant account ID and the authentication insight options | PaymentMethodNonceRequest |

#### Method find

Signatures:

-   com.braintreegateway.PaymentMethodNonce find(String paymentMethodNonce);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **paymentMethodNonce** | The payment method nonce to find | String |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: plan

**Only producer is supported**

The plan API is defined in the syntax as follows:

```none
braintree:plan/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**all**](#_api_plan_method_all) |  | Lists all the subscription plans |
| [**create**](#_api_plan_method_create) |  | Creates a subscription plan |
| [**find**](#_api_plan_method_find) |  | Finds a subscription plan by ID |
| [**update**](#_api_plan_method_update) |  | Updates a subscription plan |

#### Method all

Signatures:

-   java.util.List<com.braintreegateway.Plan> all();
    

The braintree/all API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Plan> create(com.braintreegateway.PlanRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the attributes of the plan, such as the name, the price and the billing frequency | PlanRequest |

#### Method find

Signatures:

-   com.braintreegateway.Plan find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the plan | String |

#### Method update

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Plan> update(String id, com.braintreegateway.PlanRequest request);
    

The braintree/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the plan | String |
| **request** | The request with the attributes of the plan, such as the name, the price and the billing frequency | PlanRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: report

**Only producer is supported**

The report API is defined in the syntax as follows:

```none
braintree:report/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**transactionLevelFees**](#_api_report_method_transactionLevelFees) |  | Gets the transaction-level fee report of a date |

#### Method transactionLevelFees

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.TransactionLevelFeeReport> transactionLevelFees(com.braintreegateway.TransactionLevelFeeReportRequest request);
    

The braintree/transactionLevelFees API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the date of the report, and optionally the merchant account ID | TransactionLevelFeeReportRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: settlementBatchSummary

**Only producer is supported**

The settlementBatchSummary API is defined in the syntax as follows:

```none
braintree:settlementBatchSummary/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**generate**](#_api_settlementBatchSummary_method_generate) |  | Generates the settlement batch summary of a settlement date, with the totals of the sales and credits of each batch |

#### Method generate

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.SettlementBatchSummary> generate(java.util.Calendar settlementDate);
    
-   com.braintreegateway.Result<com.braintreegateway.SettlementBatchSummary> generate(java.util.Calendar settlementDate, String groupByCustomField);
    

The braintree/generate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **groupByCustomField** | The name of a custom field of the transactions to group the summary by | String |
| **settlementDate** | The settlement date; only the date is sent, as yyyy-MM-dd in the time zone of the Calendar | Calendar |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: subscription

**Only producer is supported**

The subscription API is defined in the syntax as follows:

```none
braintree:subscription/methodName?[parameters]
```

The 7 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**cancel**](#_api_subscription_method_cancel) |  | Cancels a subscription; a canceled subscription cannot be reactivated |
| [**create**](#_api_subscription_method_create) |  | Creates a Subscription |
| [**delete**](#_api_subscription_method_delete) |  | Deletes a subscription by ID; not in the Braintree API reference, use cancel to stop a subscription |
| [**find**](#_api_subscription_method_find) |  | Finds a Subscription by id |
| [**retryCharge**](#_api_subscription_method_retryCharge) |  | Retries the charge of a past due subscription and returns the transaction |
| [**search**](#_api_subscription_method_search) |  | Finds the subscriptions that match the query; the returned ResourceCollection fetches them in pages while it is iterated |
| [**update**](#_api_subscription_method_update) |  | Updates a Subscription |

#### Method cancel

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Subscription> cancel(String id);
    

The braintree/cancel API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the subscription to cancel | String |

#### Method create

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Subscription> create(com.braintreegateway.SubscriptionRequest request);
    

The braintree/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the plan ID, the payment method token and the other attributes of the subscription | SubscriptionRequest |

#### Method delete

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Subscription> delete(String customerId, String id);
    

The braintree/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **customerId** | Not used: the SDK sends only the ID of the subscription | String |
| **id** | The ID of the subscription to delete | String |

#### Method find

Signatures:

-   com.braintreegateway.Subscription find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the Subscription | String |

#### Method retryCharge

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> retryCharge(String subscriptionId);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> retryCharge(String subscriptionId, Boolean submitForSettlement);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> retryCharge(String subscriptionId, java.math.BigDecimal amount);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> retryCharge(String subscriptionId, java.math.BigDecimal amount, Boolean submitForSettlement);
    

The braintree/retryCharge API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **amount** | The amount to charge; when not set, the balance of the subscription is charged | BigDecimal |
| **submitForSettlement** | Whether to submit the transaction for settlement when the retry succeeds | Boolean |
| **subscriptionId** | The ID of the past due subscription | String |

#### Method search

Signatures:

-   com.braintreegateway.ResourceCollection<com.braintreegateway.Subscription> search(com.braintreegateway.SubscriptionSearchRequest searchRequest);
    

The braintree/search API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **searchRequest** | The search query of the subscriptions | SubscriptionSearchRequest |

#### Method update

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Subscription> update(String id, com.braintreegateway.SubscriptionRequest request);
    

The braintree/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the Subscription | String |
| **request** | The request with the attributes of the subscription to update | SubscriptionRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: transaction

**Only producer is supported**

The transaction API is defined in the syntax as follows:

```none
braintree:transaction/methodName?[parameters]
```

The 16 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**adjustAuthorization**](#_api_transaction_method_adjustAuthorization) |  | Adjusts the amount of an authorized transaction, up by an incremental authorization or down by a partial reversal |
| [**cancelRelease**](#_api_transaction_method_cancelRelease) |  | Cancels the pending release of a transaction from escrow |
| [**cloneTransaction**](#_api_transaction_method_cloneTransaction) |  | Creates a new transaction with the attributes of an existing transaction and a new amount |
| [**credit**](#_api_transaction_method_credit) |  | Creates a credit Transaction |
| [**find**](#_api_transaction_method_find) |  | Finds a Transaction by id |
| [**packageTracking**](#_api_transaction_method_packageTracking) |  | Adds the tracking details of a shipped package to a transaction |
| [**refund**](#_api_transaction_method_refund) |  | Refunds all or part of a previous sale Transaction |
| [**releaseFromEscrow**](#_api_transaction_method_releaseFromEscrow) |  | Releases a transaction held in escrow |
| [**reverse**](#_api_transaction_method_reverse) |  | Reverses a transaction: voids it when it can still be voided, otherwise creates a full refund |
| [**sale**](#_api_transaction_method_sale) |  | Creates a sale Transaction |
| [**search**](#_api_transaction_method_search) |  | Finds the transactions that match the query; the returned ResourceCollection fetches them in pages while it is iterated |
| [**submitForPartialSettlement**](#_api_transaction_method_submitForPartialSettlement) |  | Settles part of the amount of an authorized transaction, as a new child transaction |
| [**submitForSettlement**](#_api_transaction_method_submitForSettlement) |  | Submits an authorized transaction for settlement |
| [**updateCustomFields**](#_api_transaction_method_updateCustomFields) |  | Updates the custom fields of a transaction |
| [**updateDetails**](#_api_transaction_method_updateDetails) |  | Updates details for a transaction that has been submitted for settlement |
| [**voidTransaction**](#_api_transaction_method_voidTransaction) |  | Voids the transaction with the given id |

#### Method adjustAuthorization

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> adjustAuthorization(String id, com.braintreegateway.TransactionRequest request);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> adjustAuthorization(String id, java.math.BigDecimal amount);
    

The braintree/adjustAuthorization API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **amount** | The new authorized amount | BigDecimal |
| **id** | The ID of the authorized transaction to adjust | String |
| **request** | The request with the new authorized amount | TransactionRequest |

#### Method cancelRelease

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> cancelRelease(String id);
    

The braintree/cancelRelease API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction whose release from escrow to cancel | String |

#### Method cloneTransaction

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> cloneTransaction(String id, com.braintreegateway.TransactionCloneRequest cloneRequest);
    

The braintree/cloneTransaction API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **cloneRequest** | The request with the amount, the channel and the option to submit the new transaction for settlement | TransactionCloneRequest |
| **id** | The ID of the transaction to clone | String |

#### Method credit

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> credit(com.braintreegateway.TransactionRequest request);
    

The braintree/credit API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the amount and the payment method of the credit | TransactionRequest |

#### Method find

Signatures:

-   com.braintreegateway.Transaction find(String id);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the Transaction | String |

#### Method packageTracking

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> packageTracking(String id, com.braintreegateway.PackageTrackingRequest packageTrackingRequest);
    

The braintree/packageTracking API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction to add the package tracking details to | String |
| **packageTrackingRequest** | The request with the carrier, the tracking number and the line items of the package | PackageTrackingRequest |

#### Method refund

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> refund(String id);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> refund(String id, com.braintreegateway.TransactionRefundRequest refundRequest);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> refund(String id, java.math.BigDecimal amount);
    

The braintree/refund API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **amount** | The amount to refund; when not set, the full amount of the transaction is refunded | BigDecimal |
| **id** | The ID of the sale transaction to refund | String |
| **refundRequest** | The request with the amount, the order ID and the merchant account ID of the refund | TransactionRefundRequest |

#### Method releaseFromEscrow

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> releaseFromEscrow(String id);
    

The braintree/releaseFromEscrow API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction to release from escrow | String |

#### Method reverse

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> reverse(String id);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> reverse(String id, com.braintreegateway.TransactionReverseRequest reverseRequest);
    

The braintree/reverse API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The id of the transaction to reverse | String |
| **reverseRequest** | The optional request with an API request key, for idempotency | TransactionReverseRequest |

#### Method sale

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> sale(com.braintreegateway.TransactionRequest request);
    

The braintree/sale API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **request** | The request with the amount, the payment method nonce or token, and the options of the sale | TransactionRequest |

#### Method search

Signatures:

-   com.braintreegateway.ResourceCollection<com.braintreegateway.Transaction> search(com.braintreegateway.TransactionSearchRequest query);
    

The braintree/search API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **query** | The search query | TransactionSearchRequest |

#### Method submitForPartialSettlement

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> submitForPartialSettlement(String id, com.braintreegateway.TransactionRequest request);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> submitForPartialSettlement(String id, java.math.BigDecimal amount);
    

The braintree/submitForPartialSettlement API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **amount** | The amount of the partial settlement | BigDecimal |
| **id** | The ID of the authorized transaction to settle in part | String |
| **request** | The request with the amount and the other attributes of the partial settlement | TransactionRequest |

#### Method submitForSettlement

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> submitForSettlement(String id);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> submitForSettlement(String id, com.braintreegateway.TransactionRequest request);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> submitForSettlement(String id, java.math.BigDecimal amount);
    

The braintree/submitForSettlement API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **amount** | The amount to settle, at most the authorized amount; when not set, the authorized amount is settled | BigDecimal |
| **id** | The ID of the transaction to submit for settlement | String |
| **request** | The request with the amount and the other attributes of the settlement, such as the order ID | TransactionRequest |

#### Method updateCustomFields

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> updateCustomFields(String id, com.braintreegateway.TransactionRequest request);
    

The braintree/updateCustomFields API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction to update | String |
| **request** | The request with the custom fields to update | TransactionRequest |

#### Method updateDetails

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> updateDetails(String id, com.braintreegateway.TransactionRequest request);
    

The braintree/updateDetails API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction to update | String |
| **request** | The request with the amount, the order ID and the descriptor to update | TransactionRequest |

#### Method voidTransaction

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> voidTransaction(String id);
    
-   com.braintreegateway.Result<com.braintreegateway.Transaction> voidTransaction(String id, com.braintreegateway.TransactionVoidRequest voidRequest);
    

The braintree/voidTransaction API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **id** | The ID of the transaction to void | String |
| **voidRequest** | The optional request with an API request key, for idempotency | TransactionVoidRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: usBankAccount

**Only producer is supported**

The usBankAccount API is defined in the syntax as follows:

```none
braintree:usBankAccount/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**find**](#_api_usBankAccount_method_find) |  | Finds a US bank account payment method by its token |
| [**sale**](#_api_usBankAccount_method_sale) |  | Creates a sale transaction with a US bank account payment method and submits it for settlement |

#### Method find

Signatures:

-   com.braintreegateway.UsBankAccount find(String token);
    

The braintree/find API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **token** | The token of the US bank account payment method | String |

#### Method sale

Signatures:

-   com.braintreegateway.Result<com.braintreegateway.Transaction> sale(String token, com.braintreegateway.TransactionRequest transactionRequest);
    

The braintree/sale API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **token** | The token of the US bank account payment method to charge | String |
| **transactionRequest** | The request with the amount and the other attributes of the transaction; the SDK changes this request, setting the payment method token and submitForSettlement to true | TransactionRequest |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

### API: webhookNotification

**Only producer is supported**

The webhookNotification API is defined in the syntax as follows:

```none
braintree:webhookNotification/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**parse**](#_api_webhookNotification_method_parse) |  | Verifies the signature of a webhook notification and parses its payload |
| [**parseWithoutSignatureVerification**](#_api_webhookNotification_method_parseWithoutSignatureVerification) |  | Parses the payload of a webhook notification without verifying its signature, so the payload is not authenticated; only for select merchants, use parse instead |
| [**verify**](#_api_webhookNotification_method_verify) |  | Answers the verification challenge that Braintree sends to a webhook URL, and returns the response to send back |

#### Method parse

Signatures:

-   com.braintreegateway.WebhookNotification parse(String signature, String payload);
    

The braintree/parse API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **payload** | The bt\_payload value of the webhook notification, Base64-encoded XML | String |
| **signature** | The bt\_signature value of the webhook notification | String |

#### Method parseWithoutSignatureVerification

Signatures:

-   com.braintreegateway.WebhookNotification parseWithoutSignatureVerification(String payload);
    

The braintree/parseWithoutSignatureVerification API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **payload** | The bt\_payload value of the webhook notification, Base64-encoded XML | String |

#### Method verify

Signatures:

-   String verify(String challenge);
    

The braintree/verify API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **challenge** | The bt\_challenge value that Braintree sends to the webhook URL, 20 to 32 hexadecimal characters | String |

In addition to the parameters above, the braintree API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelBraintree.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelBraintree.myParameterNameHere` header.

## Message Headers

The Braintree component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelBraintree.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-braintree/latest/org/apache/camel/component/braintree/internal/BraintreeConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelBraintree.customerId holds the customerId parameter. The name without the dot, such as CamelBraintreeCustomerId, works too. |  | Object |

## Message Body

The message body at each side of the Braintree component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is used only when inBody names a parameter of the method, and must then be of the type of that parameter: a request object such as the TransactionRequest for request of transaction/sale, or text for an id. A Map or JSON or XML text is not turned into a request: build it first. Without inBody the arguments come from the options and the CamelBraintree. headers.
Not known when `inBody` is set.

 |
| **Producer output** | `pojo`, `iterator`, `list` or `text` | The return value of the method: a Result for the methods that change data, such as transaction/sale, which does not fail the exchange when Braintree rejects the request: isSuccess() is then false and the errors are in the Result; the model object of a find, such as a Customer; a ResourceCollection for search and customer/all, which fetches the records while it is iterated; a List for plan/all; text for clientToken/generate, oauth/connectUrl and webhookNotification/verify. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).