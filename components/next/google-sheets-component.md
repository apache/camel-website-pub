# Google Sheets

The Google Sheets component provides access to [Google Sheets](http://google.com/sheets) via the [Google Sheets Web APIs](https://developers.google.com/sheets/api/reference/rest/).

Google Sheets uses the [OAuth 2.0 protocol](https://developers.google.com/accounts/docs/OAuth2) for authenticating a Google account and authorizing access to user data. Before you can use this component, you will need to [create an account and generate OAuth credentials](https://developers.google.com/google-apps/sheets/auth). Credentials consist of a `clientId`, `clientSecret`, and a `refreshToken`. A handy resource for generating a long-lived `refreshToken` is the [OAuth playground](https://developers.google.com/oauthplayground).

In the case of a [service account](https://developers.google.com/identity/protocols/oauth2#serviceaccount), credentials consist of a JSON-file (serviceAccountKey). You can also use [delegation domain-wide authority](https://developers.google.com/identity/protocols/oauth2/service-account#delegatingauthority) (delegate) and one, several, or all possible [Sheets API Auth Scopes](https://developers.google.com/sheets/api/guides/authorizing).

-   **Category**: Cloud, Document
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-sheets.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-sheets.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-sheets</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-sheets-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-sheets</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-sheets` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

The GoogleSheets Component uses the following URI format:

```
google-sheets://endpoint-prefix/endpoint?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (33) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

Endpoint prefix can be one of:

-   spreadsheets
    
-   data
    

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details. The credential options and the standard parameters `oauthToken`, `key`, `quotaUser`, `userIp` and `callback` of the Google API are never set on the request from options or headers: the client always calls the API with the credential of the endpoint.

## Usage

The endpoint is the API name and the method name, such as `data/get`. The parameters of the method are endpoint options or headers with the `CamelGoogleSheets.` prefix. The following route reads a range of a spreadsheet; the result is a `ValueRange` with the rows in `values`:

```yaml
- route:
    from:
      uri: direct:readOrders
      steps:
        - to:
            uri: google-sheets:data/get
            parameters:
              spreadsheetId: "{{google.spreadsheetId}}"
              range: "Orders!A1:C10"
              clientId: "{{google.clientId}}"
              clientSecret: "{{google.clientSecret}}"
              refreshToken: "{{google.refreshToken}}"
              applicationName: camel-example
        - log:
            message: "Rows: ${body.values}"
```

The values of a spreadsheet are read and written with the `data` API, such as `data/get`, `data/update` and `data/append`; the `spreadsheets` API works on the spreadsheet itself, such as `spreadsheets/create` and `spreadsheets/get`.

The consumer calls the method on every poll and sends one message with the result, such as the `ValueRange` of `data/get` with all the rows of the range. No method returns a list, so the `splitResult` option has no effect on this component: it does not give one message per row. For one message per row, use the [Google Sheets Stream](google-sheets-stream-component.md) component with `splitResults=true`.

## ValueInputOption

The `data/append` and `data/update` APIs require the value input option, set as the following header (or the `valueInputOption` endpoint option), with one of the enum values. The `data/batchUpdate` API carries it in the request body (`BatchUpdateValuesRequest`) instead:

<table class="tableblock frame-all grid-all stretch"><colgroup><col> <col> <col></colgroup><tbody><tr><td class="tableblock halign-left valign-top"><strong>Header</strong></td><td class="tableblock halign-left valign-top"><strong>Enum</strong></td><td class="tableblock halign-left valign-top"><strong>Description</strong></td></tr><tr><td class="tableblock halign-left valign-top"><code>CamelGoogleSheets.valueInputOption</code></td><td class="tableblock halign-left valign-top"><code>RAW</code></td><td class="tableblock halign-left valign-top">The values the user has entered will not be parsed and will be stored as-is.</td></tr><tr><td class="tableblock halign-left valign-top"><code>CamelGoogleSheets.valueInputOption</code></td><td class="tableblock halign-left valign-top"><code>USER_ENTERED</code></td><td class="tableblock halign-left valign-top">The values will be parsed as if the user typed them into the UI. Numbers will stay as numbers, but strings may be converted to numbers, dates, etc. following the same rules that are applied when entering text into a cell via the Google Sheets UI.</td></tr></tbody></table>

## More information

For more information on the endpoints and options see API documentation at: [https://developers.google.com/sheets/api/reference/rest/](https://developers.google.com/sheets/api/reference/rest/)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Sheets endpoint is configured using URI syntax:

```
google-sheets:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (common) | 
**Required** The API to use: spreadsheets works on the spreadsheet itself (such as create, get and batchUpdate), data reads and writes the cell values of a spreadsheet.

Enum values:

-   SPREADSHEETS
    
-   DATA
    





 |  | GoogleSheetsApiName |
| **methodName** (common) | 

**Required** The method of the API to call, such as get, update or append. Each API has its own methods.

Enum values:

-   append
    
-   batchClear
    
-   batchClearByDataFilter
    
-   batchGet
    
-   batchGetByDataFilter
    
-   batchUpdate
    
-   batchUpdateByDataFilter
    
-   clear
    
-   create
    
-   get
    
-   getByDataFilter
    
-   update
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The application name that the client sends in the User-Agent header of each request, such as camel-google-sheets/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application. When clientId and clientSecret are both set, the client uses OAuth 2.0 with accessToken and refreshToken; otherwise it uses serviceAccountKey, or the Application Default Credentials when that is not set either. |  | String |
| **delegate** (common) | The email address of the user that the service account impersonates, with domain-wide delegation. Used only with serviceAccountKey. |  | String |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes to request, separated by commas, such as [https://www.googleapis.com/auth/spreadsheets](https://www.googleapis.com/auth/spreadsheets) (see SheetsScopes). They apply to serviceAccountKey and to the Application Default Credentials; with clientId and clientSecret the scopes are those granted with the refresh token, and this option is not used. No scopes are requested by default. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **splitResult** (consumer) | When consumer return an array or collection this will generate one exchange per element, and their routes will be executed once for each exchange. Set this value to false to use a single exchange for the entire list or array. | true | boolean |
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
| **accessToken** (security) | The OAuth 2.0 access token, used with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used with clientId and clientSecret to obtain a new access token whenever the current one expires. Needed when the application runs for a long time. |  | String |
| **serviceAccountKey** (security) | The JSON key file of a service account, used when clientId and clientSecret are not set. It is loaded from the classpath by default; use a prefix such as file: for another location. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-sheets.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The application name that the client sends in the User-Agent header of each request, such as camel-google-sheets/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application. When clientId and clientSecret are both set, the client uses OAuth 2.0 with accessToken and refreshToken; otherwise it uses serviceAccountKey, or the Application Default Credentials when that is not set either. |  | String |
| **configuration** (common) | The shared configuration, whose options the endpoints use as defaults. |  | GoogleSheetsConfiguration |
| **delegate** (common) | The email address of the user that the service account impersonates, with domain-wide delegation. Used only with serviceAccountKey. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes to request, separated by commas, such as [https://www.googleapis.com/auth/spreadsheets](https://www.googleapis.com/auth/spreadsheets) (see SheetsScopes). They apply to serviceAccountKey and to the Application Default Credentials; with clientId and clientSecret the scopes are those granted with the refresh token, and this option is not used. No scopes are requested by default. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **splitResult** (consumer) | When consumer return an array or collection this will generate one exchange per element, and their routes will be executed once for each exchange. Set this value to false to use a single exchange for the entire list or array. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | The factory that creates the Google Sheets client of each endpoint. By default, BatchGoogleSheetsClientFactory. |  | GoogleSheetsClientFactory |
| **accessToken** (security) | The OAuth 2.0 access token, used with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used with clientId and clientSecret to obtain a new access token whenever the current one expires. Needed when the application runs for a long time. |  | String |
| **serviceAccountKey** (security) | The JSON key file of a service account, used when clientId and clientSecret are not set. It is loaded from the classpath by default; use a prefix such as file: for another location. |  | String |

## API Parameters (2 APIs)

The Google Sheets endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
google-sheets:apiName/methodName
```

There are 2 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**data**](#_api_data) | Both | The values collection of methods |
| [**spreadsheets**](#_api_spreadsheets) | Both | The spreadsheets collection of methods |

Each API is documented in the following sections to come.

### API: data

**Both producer and consumer are supported**

The data API is defined in the syntax as follows:

```none
google-sheets:data/methodName?[parameters]
```

The 10 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**append**](#_api_data_method_append) |  | Appends values to a spreadsheet |
| [**batchClear**](#_api_data_method_batchClear) |  | Clears one or more ranges of values from a spreadsheet |
| [**batchClearByDataFilter**](#_api_data_method_batchClearByDataFilter) |  | Clears the ranges of values that match the given data filters; formatting and data validation are kept |
| [**batchGet**](#_api_data_method_batchGet) |  | Returns one or more ranges of values from a spreadsheet |
| [**batchGetByDataFilter**](#_api_data_method_batchGetByDataFilter) |  | Returns one or more ranges of values that match the specified data filters |
| [**batchUpdate**](#_api_data_method_batchUpdate) |  | Sets values in one or more ranges of a spreadsheet |
| [**batchUpdateByDataFilter**](#_api_data_method_batchUpdateByDataFilter) |  | Sets values in the ranges that match the given data filters |
| [**clear**](#_api_data_method_clear) |  | Clears values from a spreadsheet |
| [**get**](#_api_data_method_get) |  | Returns a range of values from a spreadsheet |
| [**update**](#_api_data_method_update) |  | Sets values in a range of a spreadsheet |

#### Method append

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Append append(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ValueRange values);
    

The google-sheets/append API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeValuesInResponse** | Whether the response includes the values of the written cells, false by default | Boolean |
| **insertDataOption** | How the input data is inserted: OVERWRITE (the default) writes over the cells after the table, INSERT\_ROWS inserts new rows | String |
| **range** | The range in A1 notation, such as Sheet1!A1:C1, to search for a table of data; the values are appended after the last row of the table | String |
| **responseDateTimeRenderOption** | How dates, times and durations are rendered in the response: SERIAL\_NUMBER (the default) or FORMATTED\_STRING; ignored when responseValueRenderOption is FORMATTED\_VALUE | String |
| **responseValueRenderOption** | How values are rendered in the response: FORMATTED\_VALUE (the default), UNFORMATTED\_VALUE or FORMULA | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |
| **valueInputOption** | How the input data is interpreted: RAW (stored as is) or USER\_ENTERED (parsed as if typed into the Sheets UI); Google requires it, set it as an endpoint option or the CamelGoogleSheets.valueInputOption header | String |
| **values** | The values to append, as a ValueRange with the rows in values | ValueRange |

#### Method batchClear

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchClear batchClear(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchClearValuesRequest batchClearValuesRequest);
    

The google-sheets/batchClear API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchClearValuesRequest** | The request with the ranges to clear | BatchClearValuesRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchClearByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchClearByDataFilter batchClearByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchClearValuesByDataFilterRequest content);
    

The google-sheets/batchClearByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The request with the data filters of the ranges to clear | BatchClearValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchGet

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchGet batchGet(String spreadsheetId);
    

The google-sheets/batchGet API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **dateTimeRenderOption** | How dates, times and durations are rendered in the output: SERIAL\_NUMBER (the default) or FORMATTED\_STRING; ignored when valueRenderOption is FORMATTED\_VALUE | String |
| **majorDimension** | The major dimension of the result: ROWS (the default) or COLUMNS | String |
| **ranges** | The ranges to read, in A1 or R1C1 notation, such as Sheet1!A1:C10 | List |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |
| **valueRenderOption** | How values are rendered in the output: FORMATTED\_VALUE (the default), UNFORMATTED\_VALUE or FORMULA | String |

#### Method batchGetByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchGetByDataFilter batchGetByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchGetValuesByDataFilterRequest batchGetValuesByDataFilterRequest);
    

The google-sheets/batchGetByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchGetValuesByDataFilterRequest** | The request with the data filters of the ranges to read and the render options | BatchGetValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |

#### Method batchUpdate

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchUpdate batchUpdate(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateValuesRequest batchUpdateValuesRequest);
    

The google-sheets/batchUpdate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateValuesRequest** | The request with the valueInputOption and the value ranges to write | BatchUpdateValuesRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchUpdateByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchUpdateByDataFilter batchUpdateByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateValuesByDataFilterRequest batchUpdateValuesByDataFilterRequest);
    

The google-sheets/batchUpdateByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateValuesByDataFilterRequest** | The request with the valueInputOption and the values to write to the ranges that match its data filters | BatchUpdateValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method clear

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Clear clear(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ClearValuesRequest clearValuesRequest);
    

The google-sheets/clear API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **clearValuesRequest** | The body of the request, an empty ClearValuesRequest | ClearValuesRequest |
| **range** | The range to clear, in A1 or R1C1 notation, such as Sheet1!A1:C10 | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method get

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Get get(String spreadsheetId, String range);
    

The google-sheets/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **dateTimeRenderOption** | How dates, times and durations are rendered in the output: SERIAL\_NUMBER (the default) or FORMATTED\_STRING; ignored when valueRenderOption is FORMATTED\_VALUE | String |
| **majorDimension** | The major dimension of the result: ROWS (the default) or COLUMNS | String |
| **range** | The range to read, in A1 or R1C1 notation, such as Sheet1!A1:C10 | String |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |
| **valueRenderOption** | How values are rendered in the output: FORMATTED\_VALUE (the default), UNFORMATTED\_VALUE or FORMULA | String |

#### Method update

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Update update(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ValueRange values);
    

The google-sheets/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeValuesInResponse** | Whether the response includes the values of the written cells, false by default | Boolean |
| **range** | The range to write, in A1 notation, such as Sheet1!A1:C10 | String |
| **responseDateTimeRenderOption** | How dates, times and durations are rendered in the response: SERIAL\_NUMBER (the default) or FORMATTED\_STRING; ignored when responseValueRenderOption is FORMATTED\_VALUE | String |
| **responseValueRenderOption** | How values are rendered in the response: FORMATTED\_VALUE (the default), UNFORMATTED\_VALUE or FORMULA | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |
| **valueInputOption** | How the input data is interpreted: RAW (stored as is) or USER\_ENTERED (parsed as if typed into the Sheets UI); Google requires it, set it as an endpoint option or the CamelGoogleSheets.valueInputOption header | String |
| **values** | The values to write, as a ValueRange with the rows in values; its range must be the same as or within range | ValueRange |

In addition to the parameters above, the google-sheets API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleSheets.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleSheets.myParameterNameHere` header.

### API: spreadsheets

**Both producer and consumer are supported**

The spreadsheets API is defined in the syntax as follows:

```none
google-sheets:spreadsheets/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**batchUpdate**](#_api_spreadsheets_method_batchUpdate) |  | Applies one or more updates to the spreadsheet |
| [**create**](#_api_spreadsheets_method_create) |  | Creates a spreadsheet, returning the newly created spreadsheet |
| [**get**](#_api_spreadsheets_method_get) |  | Returns the spreadsheet at the given ID |
| [**getByDataFilter**](#_api_spreadsheets_method_getByDataFilter) |  | Returns the parts of a spreadsheet that match the given data filters |

#### Method batchUpdate

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.BatchUpdate batchUpdate(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateSpreadsheetRequest batchUpdateSpreadsheetRequest);
    

The google-sheets/batchUpdate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateSpreadsheetRequest** | The request with the list of updates to apply, such as addSheet, updateCells or repeatCell; they are applied together or not at all | BatchUpdateSpreadsheetRequest |
| **spreadsheetId** | The spreadsheet to apply the updates to | String |

#### Method create

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Create create(com.google.api.services.sheets.v4.model.Spreadsheet content);
    

The google-sheets/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The spreadsheet to create, such as its properties with the title and its sheets | Spreadsheet |

#### Method get

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Get get(String spreadsheetId);
    

The google-sheets/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **excludeTablesInBandedRanges** | True if tables should be excluded in the banded ranges | Boolean |
| **includeGridData** | Whether to return the grid data, false by default; ignored when a field mask is set | Boolean |
| **ranges** | The ranges to retrieve from the spreadsheet, in A1 notation, such as Sheet1!A1:C10 | List |
| **spreadsheetId** | The spreadsheet to request | String |

#### Method getByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.GetByDataFilter getByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.GetSpreadsheetByDataFilterRequest getSpreadsheetByDataFilterRequest);
    

The google-sheets/getByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **getSpreadsheetByDataFilterRequest** | The request with the data filters of the data to return and whether to include the grid data | GetSpreadsheetByDataFilterRequest |
| **spreadsheetId** | The spreadsheet to request | String |

In addition to the parameters above, the google-sheets API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleSheets.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleSheets.myParameterNameHere` header.

## Message Headers

The Google Sheets component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleSheets.** (producer) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/internal/GoogleSheetsConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method: the header CamelGoogleSheets.spreadsheetId holds the spreadsheetId parameter. The name without the dot, such as CamelGoogleSheetsRange for the range parameter, works too. |  | Object |

## Message Body

The message body at each side of the Google Sheets component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | One message per poll with the return value of the method: a Google Sheets model object, such as the ValueRange of data/get, which is one message and not split per row. No method returns a list, so splitResult has no effect: google-sheets-stream with splitResults gives one message per row. The model classes are GenericJson, which is also a Map of the JSON fields. |
| **Producer input** | `any` | The body is used only when inBody names a parameter of the method, and must then be of the type of that parameter: a ValueRange for values of data/append and data/update, a Spreadsheet for content of spreadsheets/create, or text for spreadsheetId. A List of rows, JSON text or a Map is not turned into a model object: put the rows in a ValueRange, or use the google-sheets:application-x-struct transformer on JSON. Without inBody the arguments come from the options and the CamelGoogleSheets. headers.
Not known when `inBody` is set.

 |
| **Producer output** | `pojo` | The return value of the method: a Google Sheets model object, such as the ValueRange of data/get, the AppendValuesResponse of data/append or the Spreadsheet of spreadsheets/get. The model classes are GenericJson, which is also a Map of the JSON fields. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).