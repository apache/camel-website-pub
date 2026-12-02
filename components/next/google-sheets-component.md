# Google Sheets

**Since Camel 2.23**

**Both producer and consumer are supported**

The Google Sheets component provides access to [Google Sheets](http://google.com/sheets) via the [Google Sheets Web APIs](https://developers.google.com/sheets/api/reference/rest/).

Google Sheets uses the [OAuth 2.0 protocol](https://developers.google.com/accounts/docs/OAuth2) for authenticating a Google account and authorizing access to user data. Before you can use this component, you will need to [create an account and generate OAuth credentials](https://developers.google.com/google-apps/sheets/auth). Credentials consist of a `clientId`, `clientSecret`, and a `refreshToken`. A handy resource for generating a long-lived `refreshToken` is the [OAuth playground](https://developers.google.com/oauthplayground).

In the case of a [service account](https://developers.google.com/identity/protocols/oauth2#serviceaccount), credentials consist of a JSON-file (serviceAccountKey). You can also use [delegation domain-wide authority](https://developers.google.com/identity/protocols/oauth2/service-account#delegatingauthority) (delegate) and one, several, or all possible [Sheets API Auth Scopes](https://developers.google.com/sheets/api/guides/authorizing).

Maven users will need to add the following dependency to their pom.xml for this component:

```xml
<dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-google-sheets</artifactId>
        <!-- use the same version as your Camel core version -->
        <version>x.x.x</version>
</dependency>
```

## URI Format

The GoogleSheets Component uses the following URI format:

google-sheets://endpoint-prefix/endpoint?\[options\]

Endpoint prefix can be one of:

-   spreadsheets
    
-   data
    

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Google Sheets component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The application name that the client sends in the User-Agent header of each request, such as camel-google-sheets/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application. When clientId and clientSecret are both set, the client uses OAuth 2.0 with accessToken and refreshToken; otherwise it uses serviceAccountKey, or the Application Default Credentials when that is not set either. |  | String |
| **configuration** (common) | The shared configuration, whose options the endpoints use as defaults. |  | GoogleSheetsConfiguration |
| **delegate** (common) | The email address of the user that the service account impersonates, with domain-wide delegation. Used only with serviceAccountKey. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes to request, separated by commas, such as [https://www.googleapis.com/auth/spreadsheets](https://www.googleapis.com/auth/spreadsheets) (see SheetsScopes). They apply to serviceAccountKey and to the Application Default Credentials; with clientId and clientSecret the scopes are those granted with the refresh token, and this option is not used. No scopes are requested by default. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **splitResult** (consumer) | When consumer return an array or collection this will generate one exchange per element, and their routes will be executed once for each exchange. Set this value to false to use a single exchange for the entire list or array. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | The factory that creates the Google Sheets client of each endpoint. By default, BatchGoogleSheetsClientFactory. |  | GoogleSheetsClientFactory |
| **accessToken** (security) | The OAuth 2.0 access token, used with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used with clientId and clientSecret to obtain a new access token whenever the current one expires. Needed when the application runs for a long time. |  | String |
| **serviceAccountKey** (security) | The JSON key file of a service account, used when clientId and clientSecret are not set. It is loaded from the classpath by default; use a prefix such as file: for another location. |  | String |

## Endpoint Options

The Google Sheets endpoint is configured using URI syntax:

google-sheets:apiName/methodName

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
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.PollingConsumerPollingStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. |  | PollingConsumerPollStrategy |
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
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | To use a cron scheduler from either camel-spring or camel-quartz component. Use value spring or quartz for built in scheduler. | none | Object |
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

## API Parameters (2 APIs)

The Google Sheets endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

google-sheets:apiName/methodName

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
| [**batchClearByDataFilter**](#_api_data_method_batchClearByDataFilter) |  | Clears one or more ranges of values from a spreadsheet |
| [**batchGet**](#_api_data_method_batchGet) |  | Returns one or more ranges of values from a spreadsheet |
| [**batchGetByDataFilter**](#_api_data_method_batchGetByDataFilter) |  | Returns one or more ranges of values that match the specified data filters |
| [**batchUpdate**](#_api_data_method_batchUpdate) |  | Sets values in one or more ranges of a spreadsheet |
| [**batchUpdateByDataFilter**](#_api_data_method_batchUpdateByDataFilter) |  | Sets values in one or more ranges of a spreadsheet |
| [**clear**](#_api_data_method_clear) |  | Clears values from a spreadsheet |
| [**get**](#_api_data_method_get) |  | Returns a range of values from a spreadsheet |
| [**update**](#_api_data_method_update) |  | Sets values in a range of a spreadsheet |

#### Method append

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Append append(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ValueRange values);
    

The google-sheets/append API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeValuesInResponse** | Determines if the update response should include the values of the cells that were appended | Boolean |
| **insertDataOption** | How the input data should be inserted | String |
| **range** | The \[A1 notation\]([https://developers.google.com/workspace/sheets/api/guides/concepts#cell](https://developers.google.com/workspace/sheets/api/guides/concepts#cell)) of a range to search for a logical table of data. Values are appended after the last row of the table. | String |
| **responseDateTimeRenderOption** | Determines how dates, times, and durations in the response should be rendered | String |
| **responseValueRenderOption** | Determines how values in the response should be rendered | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |
| **valueInputOption** | How the input data should be interpreted | String |
| **values** | The com.google.api.services.sheets.v4.model.ValueRange | ValueRange |

#### Method batchClear

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchClear batchClear(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchClearValuesRequest batchClearValuesRequest);
    

The google-sheets/batchClear API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchClearValuesRequest** | The com.google.api.services.sheets.v4.model.BatchClearValuesRequest | BatchClearValuesRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchClearByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchClearByDataFilter batchClearByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchClearValuesByDataFilterRequest content);
    

The google-sheets/batchClearByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The com.google.api.services.sheets.v4.model.BatchClearValuesByDataFilterRequest | BatchClearValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchGet

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchGet batchGet(String spreadsheetId);
    

The google-sheets/batchGet API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **dateTimeRenderOption** | How dates, times, and durations should be represented in the output | String |
| **majorDimension** | The major dimension that results should use | String |
| **ranges** | The \[A1 notation or R1C1 notation\]([https://developers](https://developers) | List |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |
| **valueRenderOption** | How values should be represented in the output | String |

#### Method batchGetByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchGetByDataFilter batchGetByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchGetValuesByDataFilterRequest batchGetValuesByDataFilterRequest);
    

The google-sheets/batchGetByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchGetValuesByDataFilterRequest** | The com.google.api.services.sheets.v4.model.BatchGetValuesByDataFilterRequest | BatchGetValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |

#### Method batchUpdate

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchUpdate batchUpdate(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateValuesRequest batchUpdateValuesRequest);
    

The google-sheets/batchUpdate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateValuesRequest** | The com.google.api.services.sheets.v4.model.BatchUpdateValuesRequest | BatchUpdateValuesRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method batchUpdateByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.BatchUpdateByDataFilter batchUpdateByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateValuesByDataFilterRequest batchUpdateValuesByDataFilterRequest);
    

The google-sheets/batchUpdateByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateValuesByDataFilterRequest** | The com.google.api.services.sheets.v4.model.BatchUpdateValuesByDataFilterRequest | BatchUpdateValuesByDataFilterRequest |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method clear

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Clear clear(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ClearValuesRequest clearValuesRequest);
    

The google-sheets/clear API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **clearValuesRequest** | The com.google.api.services.sheets.v4.model.ClearValuesRequest | ClearValuesRequest |
| **range** | The \[A1 notation or R1C1 notation\]([https://developers.google.com/workspace/sheets/api/guides/concepts#cell](https://developers.google.com/workspace/sheets/api/guides/concepts#cell)) of the values to clear. | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |

#### Method get

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Get get(String spreadsheetId, String range);
    

The google-sheets/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **dateTimeRenderOption** | How dates, times, and durations should be represented in the output | String |
| **majorDimension** | The major dimension that results should use | String |
| **range** | The \[A1 notation or R1C1 notation\]([https://developers.google.com/workspace/sheets/api/guides/concepts#cell](https://developers.google.com/workspace/sheets/api/guides/concepts#cell)) of the range to retrieve values from. | String |
| **spreadsheetId** | The ID of the spreadsheet to retrieve data from | String |
| **valueRenderOption** | How values should be represented in the output | String |

#### Method update

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Values.Update update(String spreadsheetId, String range, com.google.api.services.sheets.v4.model.ValueRange values);
    

The google-sheets/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **includeValuesInResponse** | Determines if the update response should include the values of the cells that were updated | Boolean |
| **range** | The \[A1 notation\]([https://developers.google.com/workspace/sheets/api/guides/concepts#cell](https://developers.google.com/workspace/sheets/api/guides/concepts#cell)) of the values to update. | String |
| **responseDateTimeRenderOption** | Determines how dates, times, and durations in the response should be rendered | String |
| **responseValueRenderOption** | Determines how values in the response should be rendered | String |
| **spreadsheetId** | The ID of the spreadsheet to update | String |
| **valueInputOption** | How the input data should be interpreted | String |
| **values** | The com.google.api.services.sheets.v4.model.ValueRange | ValueRange |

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
| [**getByDataFilter**](#_api_spreadsheets_method_getByDataFilter) |  | Returns the spreadsheet at the given ID |

#### Method batchUpdate

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.BatchUpdate batchUpdate(String spreadsheetId, com.google.api.services.sheets.v4.model.BatchUpdateSpreadsheetRequest batchUpdateSpreadsheetRequest);
    

The google-sheets/batchUpdate API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **batchUpdateSpreadsheetRequest** | The com.google.api.services.sheets.v4.model.BatchUpdateSpreadsheetRequest | BatchUpdateSpreadsheetRequest |
| **spreadsheetId** | The spreadsheet to apply the updates to | String |

#### Method create

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Create create(com.google.api.services.sheets.v4.model.Spreadsheet content);
    

The google-sheets/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The com.google.api.services.sheets.v4.model.Spreadsheet | Spreadsheet |

#### Method get

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.Get get(String spreadsheetId);
    

The google-sheets/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **excludeTablesInBandedRanges** | True if tables should be excluded in the banded ranges | Boolean |
| **includeGridData** | True if grid data should be returned | Boolean |
| **ranges** | The ranges to retrieve from the spreadsheet | List |
| **spreadsheetId** | The spreadsheet to request | String |

#### Method getByDataFilter

Signatures:

-   com.google.api.services.sheets.v4.Sheets.Spreadsheets.GetByDataFilter getByDataFilter(String spreadsheetId, com.google.api.services.sheets.v4.model.GetSpreadsheetByDataFilterRequest getSpreadsheetByDataFilterRequest);
    

The google-sheets/getByDataFilter API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **getSpreadsheetByDataFilterRequest** | The com.google.api.services.sheets.v4.model.GetSpreadsheetByDataFilterRequest | GetSpreadsheetByDataFilterRequest |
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

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details.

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

Many of the APIs with Google sheets require including the following header, with one of the enum values:

<table class="tableblock frame-all grid-all stretch"><colgroup><col> <col> <col></colgroup><tbody><tr><td class="tableblock halign-left valign-top"><strong>Header</strong></td><td class="tableblock halign-left valign-top"><strong>Enum</strong></td><td class="tableblock halign-left valign-top"><strong>Description</strong></td></tr><tr><td class="tableblock halign-left valign-top"><code>CamelGoogleSheets.valueInputOption</code></td><td class="tableblock halign-left valign-top"><code>RAW</code></td><td class="tableblock halign-left valign-top">The values the user has entered will not be parsed and will be stored as-is.</td></tr><tr><td class="tableblock halign-left valign-top"><code>CamelGoogleSheets.valueInputOption</code></td><td class="tableblock halign-left valign-top"><code>USER_ENTERED</code></td><td class="tableblock halign-left valign-top">The values will be parsed as if the user typed them into the UI. Numbers will stay as numbers, but strings may be converted to numbers, dates, etc. following the same rules that are applied when entering text into a cell via the Google Sheets UI.</td></tr></tbody></table>

## More information

For more information on the endpoints and options see API documentation at: [https://developers.google.com/sheets/api/reference/rest/](https://developers.google.com/sheets/api/reference/rest/)