# FHIR

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The FHIR component integrates with the [HAPI-FHIR](http://hapifhir.io/) library, which is an open-source implementation of the [FHIR](http://hl7.org/implement/standards/fhir/) (Fast Healthcare Interoperability Resources) specification in Java.

-   **Category**: API
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/fhir.md), [Quarkus](../../camel-quarkus/next/reference/extensions/fhir.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username), [`proxyPassword`](#_endpoint_query_option_proxyPassword), [`proxyUser`](#_endpoint_query_option_proxyUser)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run fhir` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-fhir</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-fhir-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-fhir</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-fhir` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

The FHIR Component uses the following URI format:

```
fhir://endpoint-prefix/endpoint?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (47) | [Component Options](#_generated_component) (27) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

Endpoint prefix can be one of:

-   capabilities
    
-   create
    
-   delete
    
-   history
    
-   load-page
    
-   meta
    
-   operation
    
-   patch
    
-   read
    
-   search
    
-   transaction
    
-   update
    
-   validate
    

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details.

## Connect and log in

Set the server and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.fhir.serverUrl = https://fhir.example.com/r4
camel.component.fhir.accessToken = {{env:FHIR_TOKEN}}
```

For a user name and password, set `username` and `password` in place of `accessToken`. When both are set, only the token is sent.

> **Note**
> Before Camel 4.25, only `serverUrl` worked on the component. Set the login on the endpoint there.

With a wrong login, or without one, the route starts, and the first message fails: `HTTP 401 Unauthorized`.

## Usage

The URI names the API and its method, such as `fhir://read/resourceById`. The parameters of the method are endpoint options, or headers that start with `CamelFhir.`, such as `CamelFhir.stringId`. The routes below create a patient from JSON, read a patient by its id, and search patients by family name:

```yaml
- route:
    from:
      uri: direct:createPatient
      steps:
        - to:
            uri: fhir://create/resource
            parameters:
              serverUrl: http://localhost:8080/fhir
              fhirVersion: R4
              inBody: resourceAsString
        - log:
            message: "Created ${body.id.value}"
- route:
    from:
      uri: direct:readPatient
      steps:
        - setHeader:
            name: CamelFhir.stringId
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: fhir://read/resourceById
            parameters:
              serverUrl: http://localhost:8080/fhir
              fhirVersion: R4
              resourceClass: Patient
        - marshal:
            fhirJson:
              fhirVersion: R4
        - log:
            message: "${body}"
- route:
    from:
      uri: direct:searchPatients
      steps:
        - to:
            uri: fhir://search/searchByUrl
            parameters:
              serverUrl: http://localhost:8080/fhir
              fhirVersion: R4
              url: "Patient?family=Simpson"
        - log:
            message: "Found ${body.total} patients"
```

The `inBody` option names the parameter of the method that the message body is, such as `resourceAsString` in the first route. The body is converted to the type of that parameter, so a byte array, a stream or a file works for a parameter of type String. A body that cannot be converted fails the exchange before the call, with an error that names the parameter. Without `inBody` the body is not used.

After the call the message body is the result of the method: a `MethodOutcome` for create, update, patch, delete and validate, and a HAPI FHIR model object for the others, such as the `Bundle` of a search or the resource of a read. Marshal a resource or a `Bundle` with `fhirJson` or `fhirXml` to get text.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The FHIR endpoint is configured using URI syntax:

```
fhir:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (common) | 
**Required** The API to use: capabilities, create, delete, history, load-page, meta, operation, patch, read, search, transaction, update or validate.

Enum values:

-   CAPABILITIES
    
-   CREATE
    
-   DELETE
    
-   HISTORY
    
-   LOAD\_PAGE
    
-   META
    
-   OPERATION
    
-   PATCH
    
-   READ
    
-   SEARCH
    
-   TRANSACTION
    
-   UPDATE
    
-   VALIDATE
    





 |  | FhirApiName |
| **methodName** (common) | **Required** The method of the API to call, such as resourceById for read or searchByUrl for search. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **encoding** (common) | 
The encoding of the request bodies and of the responses that the client asks the server for, with the Accept header and, on GET requests, the \_format parameter. When not set, the requests are encoded as JSON.

Enum values:

-   JSON
    
-   XML
    





 |  | String |
| **fhirVersion** (common) | 

The FHIR version of the server and of the HAPI FHIR model classes, used to create the FhirContext. Not used when fhirContext or client is set.

Enum values:

-   DSTU2
    
-   DSTU2\_HL7ORG
    
-   DSTU2\_1
    
-   DSTU3
    
-   R4
    
-   R4B
    
-   R5
    





 | R4 | String |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **log** (common) | Whether to log the summary, headers and body of each request and response, with the HAPI FHIR LoggingInterceptor. | false | boolean |
| **prettyPrint** (common) | Whether to pretty-print the request bodies and to ask the server for pretty-printed responses with the \_pretty=true parameter. | false | boolean |
| **serverUrl** (common) | The base URL of the FHIR server, such as [http://localhost:8080/fhir](http://localhost:8080/fhir). Required unless client is set. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | The HAPI FHIR IGenericClient to use. When set, the endpoint uses it as is and the options that configure the client, such as serverUrl, the timeouts and the authentication, are not used. |  | IGenericClient |
| **clientFactory** (advanced) | The HAPI FHIR IRestfulClientFactory that the FhirContext uses to create the HTTP client. The timeout, proxy and validationMode options are applied to it. |  | IRestfulClientFactory |
| **compress** (advanced) | Whether to compress the request bodies (of POST, PUT and PATCH requests) with GZIP, and set the Content-Encoding: gzip header. | false | boolean |
| **connectionTimeout** (advanced) | The timeout in milliseconds to establish the TCP connection to the server. | 10000 | Integer |
| **deferModelScanning** (advanced) | Whether the FhirContext scans a model class for its children only when they are first accessed, rather than up front. This makes the startup faster. Not applied when fhirContext is set. | false | boolean |
| **fhirContext** (advanced) | The HAPI FHIR FhirContext to use. A FhirContext is expensive to create, so set it to share one between endpoints. When set, fhirVersion is not used. Timeout, proxy and validationMode options are applied to the shared context’s client factory, so endpoints sharing one context also share those settings. |  | FhirContext |
| **forceConformanceCheck** (advanced) | Whether to fetch and check the capability statement of the server when the endpoint creates its client, whatever validationMode is set to. | false | boolean |
| **sessionCookie** (advanced) | The value of the Cookie header to add to each request, such as name=value for an HTTP session cookie. |  | String |
| **socketTimeout** (advanced) | The socket timeout in milliseconds: the longest time to wait for data from the server. | 10000 | Integer |
| **summary** (advanced) | 

Asks the server to return a summary of the resources with the \_summary parameter on each request: COUNT (only the count of matches), TEXT (only the text, id, meta and mandatory elements), DATA (all elements but the text), TRUE (only the elements marked as summary) or FALSE (all elements).

Enum values:

-   COUNT
    
-   TEXT
    
-   DATA
    
-   TRUE
    
-   FALSE
    





 |  | String |
| **validationMode** (advanced) | 

Whether the client fetches the capability statement (metadata) of the server and checks its FHIR version before the first request to that server: ONCE does it once for each server base URL, NEVER does not.

Enum values:

-   NEVER
    
-   ONCE
    





 | ONCE | String |
| **proxyHost** (proxy) | The host of the HTTP proxy to connect through. Used only together with proxyPort. |  | String |
| **proxyPassword** (proxy) | The password to authenticate to the HTTP proxy with, used when proxyUser is set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy to connect through. Used only together with proxyHost. |  | Integer |
| **proxyUser** (proxy) | The user name to authenticate to the HTTP proxy with. |  | String |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **accessToken** (security) | The access token sent as a bearer token in the Authorization header of each request, such as an OAuth 2.0 access token. |  | String |
| **password** (security) | The password for HTTP basic authentication, used when username is set. Not used when accessToken is set. |  | String |
| **username** (security) | The user name for HTTP basic authentication. The password option is used with it. Not used when accessToken is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.fhir.`

All 27 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **encoding** (common) | 
The encoding of the request bodies and of the responses that the client asks the server for, with the Accept header and, on GET requests, the \_format parameter. When not set, the requests are encoded as JSON.

Enum values:

-   JSON
    
-   XML
    





 |  | String |
| **fhirVersion** (common) | 

The FHIR version of the server and of the HAPI FHIR model classes, used to create the FhirContext. Not used when fhirContext or client is set.

Enum values:

-   DSTU2
    
-   DSTU2\_HL7ORG
    
-   DSTU2\_1
    
-   DSTU3
    
-   R4
    
-   R4B
    
-   R5
    





 | R4 | String |
| **log** (common) | Whether to log the summary, headers and body of each request and response, with the HAPI FHIR LoggingInterceptor. | false | boolean |
| **prettyPrint** (common) | Whether to pretty-print the request bodies and to ask the server for pretty-printed responses with the \_pretty=true parameter. | false | boolean |
| **serverUrl** (common) | The base URL of the FHIR server, such as [http://localhost:8080/fhir](http://localhost:8080/fhir). Required unless client is set. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | The HAPI FHIR IGenericClient to use. When set, the endpoint uses it as is and the options that configure the client, such as serverUrl, the timeouts and the authentication, are not used. |  | IGenericClient |
| **clientFactory** (advanced) | The HAPI FHIR IRestfulClientFactory that the FhirContext uses to create the HTTP client. The timeout, proxy and validationMode options are applied to it. |  | IRestfulClientFactory |
| **compress** (advanced) | Whether to compress the request bodies (of POST, PUT and PATCH requests) with GZIP, and set the Content-Encoding: gzip header. | false | boolean |
| **configuration** (advanced) | The shared configuration of the endpoints: the options set in it apply to every endpoint, unless the endpoint sets them. |  | FhirConfiguration |
| **connectionTimeout** (advanced) | The timeout in milliseconds to establish the TCP connection to the server. | 10000 | Integer |
| **deferModelScanning** (advanced) | Whether the FhirContext scans a model class for its children only when they are first accessed, rather than up front. This makes the startup faster. Not applied when fhirContext is set. | false | boolean |
| **fhirContext** (advanced) | The HAPI FHIR FhirContext to use. A FhirContext is expensive to create, so set it to share one between endpoints. When set, fhirVersion is not used. Timeout, proxy and validationMode options are applied to the shared context’s client factory, so endpoints sharing one context also share those settings. |  | FhirContext |
| **forceConformanceCheck** (advanced) | Whether to fetch and check the capability statement of the server when the endpoint creates its client, whatever validationMode is set to. | false | boolean |
| **sessionCookie** (advanced) | The value of the Cookie header to add to each request, such as name=value for an HTTP session cookie. |  | String |
| **socketTimeout** (advanced) | The socket timeout in milliseconds: the longest time to wait for data from the server. | 10000 | Integer |
| **summary** (advanced) | 

Asks the server to return a summary of the resources with the \_summary parameter on each request: COUNT (only the count of matches), TEXT (only the text, id, meta and mandatory elements), DATA (all elements but the text), TRUE (only the elements marked as summary) or FALSE (all elements).

Enum values:

-   COUNT
    
-   TEXT
    
-   DATA
    
-   TRUE
    
-   FALSE
    





 |  | String |
| **validationMode** (advanced) | 

Whether the client fetches the capability statement (metadata) of the server and checks its FHIR version before the first request to that server: ONCE does it once for each server base URL, NEVER does not.

Enum values:

-   NEVER
    
-   ONCE
    





 | ONCE | String |
| **proxyHost** (proxy) | The host of the HTTP proxy to connect through. Used only together with proxyPort. |  | String |
| **proxyPassword** (proxy) | The password to authenticate to the HTTP proxy with, used when proxyUser is set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy to connect through. Used only together with proxyHost. |  | Integer |
| **proxyUser** (proxy) | The user name to authenticate to the HTTP proxy with. |  | String |
| **accessToken** (security) | The access token sent as a bearer token in the Authorization header of each request, such as an OAuth 2.0 access token. |  | String |
| **password** (security) | The password for HTTP basic authentication, used when username is set. Not used when accessToken is set. |  | String |
| **username** (security) | The user name for HTTP basic authentication. The password option is used with it. Not used when accessToken is set. |  | String |

## API Parameters (13 APIs)

The FHIR endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
fhir:apiName/methodName
```

There are 13 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**capabilities**](#_api_capabilities) | Both | API to fetch the capability statement (metadata) of the server |
| [**create**](#_api_create) | Both | API for the create operation, which creates a new resource on the server |
| [**delete**](#_api_delete) | Both | API for the delete operation, which deletes resources on the server |
| [**history**](#_api_history) | Both | API for the history operation, which fetches the versions of resources |
| [**load-page**](#_api_load-page) | Both | API to load the next or previous page of a paged result, such as a search, or a page by its URL |
| [**meta**](#_api_meta) | Both | API for the meta operations, which get, add and remove the tags, profiles and security labels of resources |
| [**operation**](#_api_operation) | Both | API to invoke extended FHIR operations, such as $everything, on the server, a resource type or a resource |
| [**patch**](#_api_patch) | Both | API for the patch operation, which applies a patch to a resource on the server |
| [**read**](#_api_read) | Both | API to read a resource from the server, by its ID or by its URL |
| [**search**](#_api_search) | Both | API to search for resources matching a given set of criteria |
| [**transaction**](#_api_transaction) | Both | API for sending a transaction (collection of resources) to the server to be executed as a single unit |
| [**update**](#_api_update) | Both | API for the update operation, which updates a resource on the server |
| [**validate**](#_api_validate) | Both | API to validate resources with the $validate operation of the server |

Each API is documented in the following sections to come.

### API: capabilities

**Both producer and consumer are supported**

The capabilities API is defined in the syntax as follows:

```none
fhir:capabilities/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**ofType**](#_api_capabilities_method_ofType) |  | Fetches the capability statement of the server, from \[base\]/metadata |

#### Method ofType

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseConformance ofType(Class<org.hl7.fhir.instance.model.api.IBaseConformance> type, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/ofType API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **type** | The capability statement class of the FHIR version, such as org.hl7.fhir.r4.model.CapabilityStatement | Class |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: create

**Both producer and consumer are supported**

The create API is defined in the syntax as follows:

```none
fhir:create/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**resource**](#_api_create_method_resource) |  | Creates a resource on the server |

#### Method resource

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resource(String resourceAsString, String url, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resource(org.hl7.fhir.instance.model.api.IBaseResource resource, String url, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **preferReturn** | The value of the Prefer header, which asks the server what to return: REPRESENTATION (the resource, then available from MethodOutcome.getResource()), MINIMAL (nothing) or OPERATION\_OUTCOME (an OperationOutcome), or null to send no Prefer header | PreferReturnEnum |
| **resource** | The resource to create | IBaseResource |
| **resourceAsString** | The resource to create, as JSON or XML text | String |
| **url** | A search URL of the form \[ResourceType\]?\[Parameters\], such as Patient?identifier=123, which makes it a conditional create: the server creates the resource only if no resource matches the URL. May be null | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: delete

**Both producer and consumer are supported**

The delete API is defined in the syntax as follows:

```none
fhir:delete/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**resource**](#_api_delete_method_resource) |  | Deletes the given resource, which is identified by its ID |
| [**resourceById**](#_api_delete_method_resourceById) |  | Deletes the resource with the given ID |
| [**resourceConditionalByUrl**](#_api_delete_method_resourceConditionalByUrl) |  | Deletes the resources that match the given search URL (a conditional delete) |

#### Method resource

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resource(org.hl7.fhir.instance.model.api.IBaseResource resource, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **resource** | The resource to delete, which must have an ID | IBaseResource |

#### Method resourceById

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resourceById(String type, String stringId, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resourceById(org.hl7.fhir.instance.model.api.IIdType id, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resourceById API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **stringId** | The ID of the resource, such as 123 | String |
| **type** | The resource type, such as Patient | String |

#### Method resourceConditionalByUrl

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resourceConditionalByUrl(String url, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resourceConditionalByUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **url** | The search URL of the resources to delete, of the form \[ResourceType\]?\[Parameters\], such as Patient?identifier=123 | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: history

**Both producer and consumer are supported**

The history API is defined in the syntax as follows:

```none
fhir:history/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**onInstance**](#_api_history_method_onInstance) |  | Fetches the history of the given resource |
| [**onServer**](#_api_history_method_onServer) |  | Fetches the history of all the resources on the server |
| [**onType**](#_api_history_method_onType) |  | Fetches the history of all the resources of the given type |

#### Method onInstance

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle onInstance(org.hl7.fhir.instance.model.api.IIdType id, Class<org.hl7.fhir.instance.model.api.IBaseBundle> returnType, Integer count, java.util.Date cutoff, org.hl7.fhir.instance.model.api.IPrimitiveType<java.util.Date> iCutoff, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onInstance API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **count** | The maximum number of resource versions to return (the \_count parameter), or null to let the server decide | Integer |
| **cutoff** | The time from which to return the resource versions: only those created at or after it (the \_since parameter), or null for all versions | Date |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **iCutoff** | The same as cutoff, as a FHIR instant or dateTime type, or null | IPrimitiveType |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **returnType** | The Bundle class of the FHIR version to return the history in, such as org.hl7.fhir.r4.model.Bundle | Class |

#### Method onServer

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle onServer(Class<org.hl7.fhir.instance.model.api.IBaseBundle> returnType, Integer count, java.util.Date cutoff, org.hl7.fhir.instance.model.api.IPrimitiveType<java.util.Date> iCutoff, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onServer API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **count** | The maximum number of resource versions to return (the \_count parameter), or null to let the server decide | Integer |
| **cutoff** | The time from which to return the resource versions: only those created at or after it (the \_since parameter), or null for all versions | Date |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **iCutoff** | The same as cutoff, as a FHIR instant or dateTime type, or null | IPrimitiveType |
| **returnType** | The Bundle class of the FHIR version to return the history in, such as org.hl7.fhir.r4.model.Bundle | Class |

#### Method onType

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle onType(Class<org.hl7.fhir.instance.model.api.IBaseResource> resourceType, Class<org.hl7.fhir.instance.model.api.IBaseBundle> returnType, Integer count, java.util.Date cutoff, org.hl7.fhir.instance.model.api.IPrimitiveType<java.util.Date> iCutoff, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onType API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **count** | The maximum number of resource versions to return (the \_count parameter), or null to let the server decide | Integer |
| **cutoff** | The time from which to return the resource versions: only those created at or after it (the \_since parameter), or null for all versions | Date |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **iCutoff** | The same as cutoff, as a FHIR instant or dateTime type, or null | IPrimitiveType |
| **resourceType** | The resource type, as a class such as org.hl7.fhir.r4.model.Patient | Class |
| **returnType** | The Bundle class of the FHIR version to return the history in, such as org.hl7.fhir.r4.model.Bundle | Class |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: load-page

**Both producer and consumer are supported**

The load-page API is defined in the syntax as follows:

```none
fhir:load-page/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**byUrl**](#_api_load-page_method_byUrl) |  | Loads the page of results at the given URL |
| [**next**](#_api_load-page_method_next) |  | Loads the next page of results, using the next link of the given bundle |
| [**previous**](#_api_load-page_method_previous) |  | Loads the previous page of results, using the previous link of the given bundle |

#### Method byUrl

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle byUrl(String url, Class<org.hl7.fhir.instance.model.api.IBaseBundle> returnType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/byUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **returnType** | The Bundle class of the FHIR version to return, such as org.hl7.fhir.r4.model.Bundle | Class |
| **url** | The URL of the page to load, such as a next link of a Bundle | String |

#### Method next

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle next(org.hl7.fhir.instance.model.api.IBaseBundle bundle, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/next API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **bundle** | The Bundle of the current page | IBaseBundle |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |

#### Method previous

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle previous(org.hl7.fhir.instance.model.api.IBaseBundle bundle, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/previous API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **bundle** | The Bundle of the current page | IBaseBundle |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: meta

**Both producer and consumer are supported**

The meta API is defined in the syntax as follows:

```none
fhir:meta/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**add**](#_api_meta_method_add) |  | Adds the tags, profiles and security labels of the given meta to the resource, without removing any |
| [**delete**](#_api_meta_method_delete) |  | Removes the tags, profiles and security labels of the given meta from the resource |
| [**getFromResource**](#_api_meta_method_getFromResource) |  | Fetches the tags, profiles and security labels of the given resource |
| [**getFromServer**](#_api_meta_method_getFromServer) |  | Fetches the tags, profiles and security labels used on the whole server |
| [**getFromType**](#_api_meta_method_getFromType) |  | Fetches the tags, profiles and security labels used by the resources of the given type |

#### Method add

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseMetaType add(org.hl7.fhir.instance.model.api.IBaseMetaType meta, org.hl7.fhir.instance.model.api.IIdType id, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/add API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **meta** | The meta with the tags, profiles and security labels to add | IBaseMetaType |

#### Method delete

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseMetaType delete(org.hl7.fhir.instance.model.api.IBaseMetaType meta, org.hl7.fhir.instance.model.api.IIdType id, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **meta** | The meta with the tags, profiles and security labels to remove | IBaseMetaType |

#### Method getFromResource

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseMetaType getFromResource(Class<org.hl7.fhir.instance.model.api.IBaseMetaType> metaType, org.hl7.fhir.instance.model.api.IIdType id, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/getFromResource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **metaType** | The Meta class of the FHIR version, such as org.hl7.fhir.r4.model.Meta | Class |

#### Method getFromServer

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseMetaType getFromServer(Class<org.hl7.fhir.instance.model.api.IBaseMetaType> metaType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/getFromServer API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **metaType** | The Meta class of the FHIR version, such as org.hl7.fhir.r4.model.Meta | Class |

#### Method getFromType

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseMetaType getFromType(Class<org.hl7.fhir.instance.model.api.IBaseMetaType> metaType, String resourceType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/getFromType API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **metaType** | The Meta class of the FHIR version, such as org.hl7.fhir.r4.model.Meta | Class |
| **resourceType** | The resource type, such as Patient | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: operation

**Both producer and consumer are supported**

The operation API is defined in the syntax as follows:

```none
fhir:operation/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**onInstance**](#_api_operation_method_onInstance) |  | Invokes the operation on the given resource |
| [**onInstanceVersion**](#_api_operation_method_onInstanceVersion) |  | Invokes the operation on the given version of a resource |
| [**onServer**](#_api_operation_method_onServer) |  | Invokes the operation on the whole server |
| [**onType**](#_api_operation_method_onType) |  | Invokes the operation on the given resource type |
| [**processMessage**](#_api_operation_method_processMessage) |  | Sends a message Bundle to the server with the $process-message operation |

#### Method onInstance

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource onInstance(org.hl7.fhir.instance.model.api.IIdType id, String name, org.hl7.fhir.instance.model.api.IBaseParameters parameters, Class<org.hl7.fhir.instance.model.api.IBaseParameters> outputParameterType, boolean useHttpGet, Class<org.hl7.fhir.instance.model.api.IBaseResource> returnType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onInstance API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **name** | The name of the operation, such as $everything (the $ is added when missing) | String |
| **outputParameterType** | The Parameters class of the FHIR version, such as org.hl7.fhir.r4.model.Parameters, to invoke the operation without input parameters. When set, parameters is not used. May be null | Class |
| **parameters** | The input parameters, as a Parameters resource of the FHIR version. Required unless outputParameterType is set | IBaseParameters |
| **returnType** | The class of the resource that the operation returns, when it returns a resource other than Parameters, such as org.hl7.fhir.r4.model.Bundle for $everything. May be null | Class |
| **useHttpGet** | Whether to invoke the operation with HTTP GET, with the parameters in the URL, rather than POST | Boolean |

#### Method onInstanceVersion

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource onInstanceVersion(org.hl7.fhir.instance.model.api.IIdType id, String name, org.hl7.fhir.instance.model.api.IBaseParameters parameters, Class<org.hl7.fhir.instance.model.api.IBaseParameters> outputParameterType, boolean useHttpGet, Class<org.hl7.fhir.instance.model.api.IBaseResource> returnType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onInstanceVersion API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type and version, such as Patient/123/\_history/2 | IIdType |
| **name** | The name of the operation, such as $everything (the $ is added when missing) | String |
| **outputParameterType** | The Parameters class of the FHIR version, such as org.hl7.fhir.r4.model.Parameters, to invoke the operation without input parameters. When set, parameters is not used. May be null | Class |
| **parameters** | The input parameters, as a Parameters resource of the FHIR version. Required unless outputParameterType is set | IBaseParameters |
| **returnType** | The class of the resource that the operation returns, when it returns a resource other than Parameters, such as org.hl7.fhir.r4.model.Bundle for $everything. May be null | Class |
| **useHttpGet** | Whether to invoke the operation with HTTP GET, with the parameters in the URL, rather than POST | Boolean |

#### Method onServer

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource onServer(String name, org.hl7.fhir.instance.model.api.IBaseParameters parameters, Class<org.hl7.fhir.instance.model.api.IBaseParameters> outputParameterType, boolean useHttpGet, Class<org.hl7.fhir.instance.model.api.IBaseResource> returnType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onServer API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **name** | The name of the operation, such as $everything (the $ is added when missing) | String |
| **outputParameterType** | The Parameters class of the FHIR version, such as org.hl7.fhir.r4.model.Parameters, to invoke the operation without input parameters. When set, parameters is not used. May be null | Class |
| **parameters** | The input parameters, as a Parameters resource of the FHIR version. Required unless outputParameterType is set | IBaseParameters |
| **returnType** | The class of the resource that the operation returns, when it returns a resource other than Parameters, such as org.hl7.fhir.r4.model.Bundle for $everything. May be null | Class |
| **useHttpGet** | Whether to invoke the operation with HTTP GET, with the parameters in the URL, rather than POST | Boolean |

#### Method onType

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource onType(Class<org.hl7.fhir.instance.model.api.IBaseResource> resourceType, String name, org.hl7.fhir.instance.model.api.IBaseParameters parameters, Class<org.hl7.fhir.instance.model.api.IBaseParameters> outputParameterType, boolean useHttpGet, Class<org.hl7.fhir.instance.model.api.IBaseResource> returnType, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/onType API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **name** | The name of the operation, such as $everything (the $ is added when missing) | String |
| **outputParameterType** | The Parameters class of the FHIR version, such as org.hl7.fhir.r4.model.Parameters, to invoke the operation without input parameters. When set, parameters is not used. May be null | Class |
| **parameters** | The input parameters, as a Parameters resource of the FHIR version. Required unless outputParameterType is set | IBaseParameters |
| **resourceType** | The resource type, as a class such as org.hl7.fhir.r4.model.Patient | Class |
| **returnType** | The class of the resource that the operation returns, when it returns a resource other than Parameters, such as org.hl7.fhir.r4.model.Bundle for $everything. May be null | Class |
| **useHttpGet** | Whether to invoke the operation with HTTP GET, with the parameters in the URL, rather than POST | Boolean |

#### Method processMessage

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle processMessage(String respondToUri, org.hl7.fhir.instance.model.api.IBaseBundle msgBundle, boolean asynchronous, Class<org.hl7.fhir.instance.model.api.IBaseBundle> responseClass, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/processMessage API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **asynchronous** | Whether to ask the server to process the message asynchronously (the async parameter), rather than synchronously | Boolean |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **msgBundle** | The message Bundle to send | IBaseBundle |
| **respondToUri** | The URL that the server sends the response to, in the response-url parameter. May be null | String |
| **responseClass** | The Bundle class of the FHIR version to return the response in, such as org.hl7.fhir.r4.model.Bundle | Class |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: patch

**Both producer and consumer are supported**

The patch API is defined in the syntax as follows:

```none
fhir:patch/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**patchById**](#_api_patch_method_patchById) |  | Applies the patch to the resource with the given ID |
| [**patchByUrl**](#_api_patch_method_patchByUrl) |  | Applies the patch to the resource that matches the given search URL (a conditional patch) |

#### Method patchById

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome patchById(String patchBody, String stringId, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome patchById(String patchBody, org.hl7.fhir.instance.model.api.IIdType id, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/patchById API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, with its resource type, such as Patient/123 | IIdType |
| **patchBody** | The patch document: a JSON Patch (RFC 6902) array or an XML Patch (RFC 5261) document; the type is detected from the text | String |
| **preferReturn** | The value of the Prefer header, which asks the server what to return: REPRESENTATION (the resource, then available from MethodOutcome.getResource()), MINIMAL (nothing) or OPERATION\_OUTCOME (an OperationOutcome), or null to send no Prefer header | PreferReturnEnum |
| **stringId** | The ID of the resource, with its resource type, such as Patient/123 | String |

#### Method patchByUrl

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome patchByUrl(String patchBody, String url, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/patchByUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **patchBody** | The patch document: a JSON Patch (RFC 6902) array or an XML Patch (RFC 5261) document; the type is detected from the text | String |
| **preferReturn** | The value of the Prefer header, which asks the server what to return: REPRESENTATION (the resource, then available from MethodOutcome.getResource()), MINIMAL (nothing) or OPERATION\_OUTCOME (an OperationOutcome), or null to send no Prefer header | PreferReturnEnum |
| **url** | The search URL of the resource to patch, of the form \[ResourceType\]?\[Parameters\], such as Patient?identifier=123 | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: read

**Both producer and consumer are supported**

The read API is defined in the syntax as follows:

```none
fhir:read/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**resourceById**](#_api_read_method_resourceById) |  | Reads the resource with the given ID |
| [**resourceByUrl**](#_api_read_method_resourceByUrl) |  | Reads the resource at the given absolute URL |

#### Method resourceById

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(Class<org.hl7.fhir.instance.model.api.IBaseResource> resource, Long longId, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(Class<org.hl7.fhir.instance.model.api.IBaseResource> resource, String stringId, String version, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(Class<org.hl7.fhir.instance.model.api.IBaseResource> resource, org.hl7.fhir.instance.model.api.IIdType id, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(String resourceClass, Long longId, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(String resourceClass, String stringId, String ifVersionMatches, String version, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceById(String resourceClass, org.hl7.fhir.instance.model.api.IIdType id, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resourceById API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource, such as Patient/123 | IIdType |
| **ifVersionMatches** | The version to send in an If-None-Match header. When it is the newest version on the server, the server answers 304 Not Modified and the result depends on returnNull, returnResource and throwError; when none of them is set, ifVersionMatches is ignored. May be null | String |
| **longId** | The ID of the resource, as a number | Long |
| **resource** | The resource type to read, as a class such as org.hl7.fhir.r4.model.Patient | Class |
| **resourceClass** | The name of the resource type to read, such as Patient | String |
| **returnNull** | True to return null when ifVersionMatches matches | Boolean |
| **returnResource** | The resource to return when ifVersionMatches matches | IBaseResource |
| **stringId** | The ID of the resource, such as 123 | String |
| **throwError** | True to throw a NotModifiedException when ifVersionMatches matches | Boolean |
| **version** | The version of the resource to read, or null to read the newest version | String |

#### Method resourceByUrl

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseResource resourceByUrl(Class<org.hl7.fhir.instance.model.api.IBaseResource> resource, String url, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceByUrl(Class<org.hl7.fhir.instance.model.api.IBaseResource> resource, org.hl7.fhir.instance.model.api.IIdType iUrl, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceByUrl(String resourceClass, String url, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseResource resourceByUrl(String resourceClass, org.hl7.fhir.instance.model.api.IIdType iUrl, String ifVersionMatches, Boolean returnNull, org.hl7.fhir.instance.model.api.IBaseResource returnResource, Boolean throwError, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resourceByUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **iUrl** | The absolute URL of the resource, such as [http://example.com/fhir/Patient/123](http://example.com/fhir/Patient/123), as an IIdType | IIdType |
| **ifVersionMatches** | The version to send in an If-None-Match header. When it is the newest version on the server, the server answers 304 Not Modified and the result depends on returnNull, returnResource and throwError; when none of them is set, ifVersionMatches is ignored. May be null | String |
| **resource** | The resource type to read, as a class such as org.hl7.fhir.r4.model.Patient | Class |
| **resourceClass** | The name of the resource type to read, such as Patient | String |
| **returnNull** | True to return null when ifVersionMatches matches | Boolean |
| **returnResource** | The resource to return when ifVersionMatches matches | IBaseResource |
| **throwError** | True to throw a NotModifiedException when ifVersionMatches matches | Boolean |
| **url** | The absolute URL of the resource, such as [http://example.com/fhir/Patient/123](http://example.com/fhir/Patient/123) | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: search

**Both producer and consumer are supported**

The search API is defined in the syntax as follows:

```none
fhir:search/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**searchByResource**](#_api_search_method_searchByResource) |  | Searches for the resources of the given type that match the given search parameters |
| [**searchByUrl**](#_api_search_method_searchByUrl) |  | Searches with the given search URL |

#### Method searchByResource

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle searchByResource(String resourceName, java.util.Map<String, java.util.List<String>> searchParameters, ca.uhn.fhir.rest.api.SearchStyleEnum searchStyle, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/searchByResource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **resourceName** | The resource type to search for, such as Patient | String |
| **searchParameters** | The search parameters, as a map from the name of a parameter to its values, such as family to Simpson, or null for none | Map |
| **searchStyle** | How the search is sent: GET (the parameters in the URL), GET\_WITH\_SEARCH (a GET to \[type\]/\_search) or POST (a POST to \[type\]/\_search with the parameters in the body). Null means POST | SearchStyleEnum |

#### Method searchByUrl

Signatures:

-   org.hl7.fhir.instance.model.api.IBaseBundle searchByUrl(String url, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/searchByUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **url** | The search URL, either relative to the server URL, such as Patient?name=foo, or absolute, such as [http://example.com/fhir/Patient?name=foo](http://example.com/fhir/Patient?name=foo), in which case the serverUrl of the endpoint is not used | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: transaction

**Both producer and consumer are supported**

The transaction API is defined in the syntax as follows:

```none
fhir:transaction/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**withBundle**](#_api_transaction_method_withBundle) |  | Sends the given transaction Bundle |
| [**withResources**](#_api_transaction_method_withResources) |  | Sends the given resources as a transaction |

#### Method withBundle

Signatures:

-   String withBundle(String stringBundle, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   org.hl7.fhir.instance.model.api.IBaseBundle withBundle(org.hl7.fhir.instance.model.api.IBaseBundle bundle, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/withBundle API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **bundle** | The transaction Bundle to send | IBaseBundle |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **stringBundle** | The transaction Bundle to send, as JSON or XML text. The response is then returned as text | String |

#### Method withResources

Signatures:

-   java.util.List<org.hl7.fhir.instance.model.api.IBaseResource> withResources(java.util.List<org.hl7.fhir.instance.model.api.IBaseResource> resources, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/withResources API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **resources** | The resources of the transaction | List |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: update

**Both producer and consumer are supported**

The update API is defined in the syntax as follows:

```none
fhir:update/methodName?[parameters]
```

The 2 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**resource**](#_api_update_method_resource) |  | Updates the resource with the given ID, or with the ID of the resource when no ID is given |
| [**resourceBySearchUrl**](#_api_update_method_resourceBySearchUrl) |  | Updates the resource that matches the given search URL (a conditional update) |

#### Method resource

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resource(String resourceAsString, String stringId, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resource(String resourceAsString, org.hl7.fhir.instance.model.api.IIdType id, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resource(org.hl7.fhir.instance.model.api.IBaseResource resource, String stringId, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resource(org.hl7.fhir.instance.model.api.IBaseResource resource, org.hl7.fhir.instance.model.api.IIdType id, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **id** | The ID of the resource to update, such as Patient/123, or null to use the ID of the resource | IIdType |
| **preferReturn** | The value of the Prefer header, which asks the server what to return: REPRESENTATION (the resource, then available from MethodOutcome.getResource()), MINIMAL (nothing) or OPERATION\_OUTCOME (an OperationOutcome), or null to send no Prefer header | PreferReturnEnum |
| **resource** | The resource to update | IBaseResource |
| **resourceAsString** | The resource to update, as JSON or XML text | String |
| **stringId** | The ID of the resource to update, such as Patient/123, or null to use the ID of the resource | String |

#### Method resourceBySearchUrl

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resourceBySearchUrl(String resourceAsString, String url, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resourceBySearchUrl(org.hl7.fhir.instance.model.api.IBaseResource resource, String url, ca.uhn.fhir.rest.api.PreferReturnEnum preferReturn, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resourceBySearchUrl API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **preferReturn** | The value of the Prefer header, which asks the server what to return: REPRESENTATION (the resource, then available from MethodOutcome.getResource()), MINIMAL (nothing) or OPERATION\_OUTCOME (an OperationOutcome), or null to send no Prefer header | PreferReturnEnum |
| **resource** | The resource to update | IBaseResource |
| **resourceAsString** | The resource to update, as JSON or XML text | String |
| **url** | The search URL of the resource to update, of the form \[ResourceType\]?\[Parameters\], such as Patient?identifier=123 | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

### API: validate

**Both producer and consumer are supported**

The validate API is defined in the syntax as follows:

```none
fhir:validate/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**resource**](#_api_validate_method_resource) |  | Validates the resource with the $validate operation of the server |

#### Method resource

Signatures:

-   ca.uhn.fhir.rest.api.MethodOutcome resource(String resourceAsString, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    
-   ca.uhn.fhir.rest.api.MethodOutcome resource(org.hl7.fhir.instance.model.api.IBaseResource resource, java.util.Map<org.apache.camel.component.fhir.api.ExtraParameters, Object> extraParameters);
    

The fhir/resource API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **extraParameters** | Extra settings of the request, as a map from ExtraParameters to their values: encodeJson, encodeXml and prettyPrint (a Boolean), cacheControlDirective (a CacheControlDirective), subsetElements (a String array), encodingEnum (an EncodingEnum), preferredResponseType (a resource class), preferredResponseTypes (a List of resource classes) and summaryEnum (a SummaryEnum). A producer also takes each of them from a header CamelFhir.<name>, such as CamelFhir.encodeJson, whose value must have that Java type. May be null | Map |
| **resource** | The resource to validate | IBaseResource |
| **resourceAsString** | The resource to validate, as JSON or XML text | String |

In addition to the parameters above, the fhir API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelFhir.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelFhir.myParameterNameHere` header.

## Message Headers

The FHIR component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFhir.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-fhir/latest/org/apache/camel/component/fhir/internal/FhirConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelFhir.url holds the url parameter. The name without the dot, such as CamelFhirUrl, works too. |  | Object |

## Message Body

The message body at each side of the FHIR component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | 
One message per poll with the return value of the method: a MethodOutcome for create, update, patch, delete and validate, and a HAPI FHIR model object of the fhirVersion for the others, such as the Bundle of a search. A List is split into one message per resource, and transaction withBundle with stringBundle gives the response as text.

-   With `apiName=TRANSACTION`: `pojo` or `text`
    





 |
| **Producer input** | `any` | The body is used only when inBody names the argument of the method it is, and then converted to the type of that argument: resourceAsString, stringBundle and url take text, which a byte array, a stream or a file converts to, and resource, bundle and resources a HAPI FHIR object or a List of them (unmarshal with fhirJson or fhirXml first). A body that cannot be converted fails the exchange before the call. Without inBody the arguments come from the options and the CamelFhir. headers.

Not known when `inBody` is set.

 |
| **Producer output** | `pojo` | 

The return value of the method: a MethodOutcome for create, update, patch, delete and validate, and a HAPI FHIR model object of the fhirVersion for the others, such as the Bundle of a search or the resource of a read; marshal a resource or a Bundle with fhirJson or fhirXml to get text. transaction gives a Bundle for withBundle with bundle, the response as text with stringBundle, and a List of the resources for withResources.

-   With `apiName=TRANSACTION`: `pojo`, `text` or `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).