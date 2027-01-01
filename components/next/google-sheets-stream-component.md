# Google Sheets Stream

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get the rows of a Google sheet, one message for each row. To write to a sheet, use the [Google Sheets](google-sheets-component.md) component.

-   **Category**: Cloud, Document
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-sheets.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-sheets.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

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

Jump to: [Endpoint Options](#_generated_endpoint) (35) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Example

This route reads the sheet `Orders` once an hour, and logs each row:

**Java**

```java
from("google-sheets-stream:{{sheet.id}}?range=Orders!A2:C"
        + "&splitResults=true&delay=3600000")
    .log("Row ${header.CamelGoogleSheetsValueIndex}: ${body}");
```

**XML**

```xml
<route>
  <from uri="google-sheets-stream:{{sheet.id}}?range=Orders!A2:C&amp;splitResults=true&amp;delay=3600000"/>
  <log message="Row ${header.CamelGoogleSheetsValueIndex}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-sheets-stream:{{sheet.id}}
      parameters:
        range: "Orders!A2:C"
        splitResults: true
        delay: 3600000
      steps:
        - log:
            message: "Row ${header.CamelGoogleSheetsValueIndex}: ${body}"
```

The body is a list with the cells of the row, such as `[1001, mug, 2]`. The ID of the sheet is the long part of its address in the browser. The range starts at `A2` here, to leave out the line with the titles.

> **Warning**
> Each poll reads **all** rows again, and not only the new ones. The default is a poll every half second, so set a `delay`. To process each row once, add an [Idempotent Consumer](eips/idempotentConsumer-eip.md).

## Login

Your application works with the sheets of a person, and this person must allow it. Do this once, as in [Login to Google Workspace](google-summary.md#_login_to_google_workspace): turn on the Google Sheets API, and get these three values:

```properties
camel.component.google-sheets-stream.client-id = {{env:GOOGLE_CLIENT_ID}}
camel.component.google-sheets-stream.client-secret = {{env:GOOGLE_CLIENT_SECRET}}
camel.component.google-sheets-stream.refresh-token = {{env:GOOGLE_REFRESH_TOKEN}}
camel.component.google-sheets-stream.application-name = my-app
```

The scope that you need is `[https://www.googleapis.com/auth/spreadsheets.readonly](https://www.googleapis.com/auth/spreadsheets.readonly)`.

## What You Get

 
| Option | What it does |
| --- | --- |
| `splitResults=true` | One message for each row. Without it, you get one message with the whole range (a `ValueRange`) |
| `majorDimension=COLUMNS` | One message for each column |
| `range=Orders!A2:C,Customers!A2:B` | Reads more than one range. Without `range`, you get facts about the document, and no cells |
| `maxResults=100` | Only the first 100 rows of the range. The others are left out |
| `valueRenderOption=UNFORMATTED_VALUE` | The number itself, and not as it looks in the sheet. So `1200` and not `1,200.00 EUR` |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Sheets Stream endpoint is configured using URI syntax:

```
google-sheets-stream:spreadsheetId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **spreadsheetId** (consumer) | **Required** The ID of the spreadsheet to poll, as found in the URL of the spreadsheet. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The application name that the client sends in the User-Agent header of each request, such as camel-google-sheets/1.0. |  | String |
| **clientId** (consumer) | The OAuth 2.0 client ID of the application. When clientId and clientSecret are both set, the client uses OAuth 2.0 with accessToken and refreshToken; otherwise it uses serviceAccountKey, or the Application Default Credentials when that is not set either. |  | String |
| **delegate** (consumer) | The email address of the user that the service account impersonates, with domain-wide delegation. Used only with serviceAccountKey. |  | String |
| **includeGridData** (consumer) | Whether the spreadsheet that a poll gets includes the grid data: the cells of each sheet with their values and formats. Only used when range is not set. | false | boolean |
| **majorDimension** (consumer) | 
Whether the values of a range are grouped by rows (ROWS) or by columns (COLUMNS). Only used when range is set.

Enum values:

-   ROWS
    
-   COLUMNS
    
-   DIMENSION\_UNSPECIFIED
    





 | ROWS | String |
| **maxResults** (consumer) | The maximum number of rows (or columns, by majorDimension) kept of each range: the values after it are dropped from the ValueRange, or with splitResults, no message is sent for them. Only used when range is set. The default 0 means no limit. |  | int |
| **range** (consumer) | The ranges whose values each poll gets, in A1 notation and separated by commas, such as Sheet1!A1:C10. When not set, each poll gets the whole spreadsheet instead. |  | String |
| **scopes** (consumer) | The OAuth 2.0 scopes to request, separated by commas, such as [https://www.googleapis.com/auth/spreadsheets.readonly](https://www.googleapis.com/auth/spreadsheets.readonly) (see SheetsScopes). They apply to serviceAccountKey and to the Application Default Credentials; with clientId and clientSecret the scopes are those granted with the refresh token, and this option is not used. No scopes are requested by default. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **splitResults** (consumer) | Whether to send one message per row (or column, by majorDimension) of each range, with the List of its values as body, instead of one message per range with its ValueRange. Only used when range is set. | false | boolean |
| **valueRenderOption** (consumer) | 

How the values of a range are rendered: FORMATTED\_VALUE as calculated and formatted by the format of the cell, UNFORMATTED\_VALUE as calculated but not formatted, FORMULA as the formula of the cell (not calculated). Only used when range is set.

Enum values:

-   FORMATTED\_VALUE
    
-   UNFORMATTED\_VALUE
    
-   FORMULA
    





 | FORMATTED\_VALUE | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-sheets-stream.`

All 20 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (consumer) | The application name that the client sends in the User-Agent header of each request, such as camel-google-sheets/1.0. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **clientId** (consumer) | The OAuth 2.0 client ID of the application. When clientId and clientSecret are both set, the client uses OAuth 2.0 with accessToken and refreshToken; otherwise it uses serviceAccountKey, or the Application Default Credentials when that is not set either. |  | String |
| **configuration** (consumer) | The shared configuration, whose options the endpoints use as defaults. |  | GoogleSheetsStreamConfiguration |
| **delegate** (consumer) | The email address of the user that the service account impersonates, with domain-wide delegation. Used only with serviceAccountKey. |  | String |
| **includeGridData** (consumer) | Whether the spreadsheet that a poll gets includes the grid data: the cells of each sheet with their values and formats. Only used when range is not set. | false | boolean |
| **majorDimension** (consumer) | 
Whether the values of a range are grouped by rows (ROWS) or by columns (COLUMNS). Only used when range is set.

Enum values:

-   ROWS
    
-   COLUMNS
    
-   DIMENSION\_UNSPECIFIED
    





 | ROWS | String |
| **maxResults** (consumer) | The maximum number of rows (or columns, by majorDimension) kept of each range: the values after it are dropped from the ValueRange, or with splitResults, no message is sent for them. Only used when range is set. The default 0 means no limit. |  | int |
| **range** (consumer) | The ranges whose values each poll gets, in A1 notation and separated by commas, such as Sheet1!A1:C10. When not set, each poll gets the whole spreadsheet instead. |  | String |
| **scopes** (consumer) | The OAuth 2.0 scopes to request, separated by commas, such as [https://www.googleapis.com/auth/spreadsheets.readonly](https://www.googleapis.com/auth/spreadsheets.readonly) (see SheetsScopes). They apply to serviceAccountKey and to the Application Default Credentials; with clientId and clientSecret the scopes are those granted with the refresh token, and this option is not used. No scopes are requested by default. |  | String |
| **splitResults** (consumer) | Whether to send one message per row (or column, by majorDimension) of each range, with the List of its values as body, instead of one message per range with its ValueRange. Only used when range is set. | false | boolean |
| **valueRenderOption** (consumer) | 

How the values of a range are rendered: FORMATTED\_VALUE as calculated and formatted by the format of the cell, UNFORMATTED\_VALUE as calculated but not formatted, FORMULA as the formula of the cell (not calculated). Only used when range is set.

Enum values:

-   FORMATTED\_VALUE
    
-   UNFORMATTED\_VALUE
    
-   FORMULA
    





 | FORMATTED\_VALUE | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | The factory that creates the Google Sheets client of each endpoint. By default, BatchGoogleSheetsClientFactory. |  | GoogleSheetsClientFactory |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **accessToken** (security) | The OAuth 2.0 access token, used with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running use. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used with clientId and clientSecret to obtain a new access token whenever the current one expires. Needed when the application runs for a long time. |  | String |
| **serviceAccountKey** (security) | The JSON key file of a service account, used when clientId and clientSecret are not set. It is loaded from the classpath by default; use a prefix such as file: for another location. |  | String |

## Message Headers

The Google Sheets Stream component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleSheetsSpreadsheetId** (consumer) Constant: [`SPREADSHEET_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#SPREADSHEET_ID) | The ID of the spreadsheet. |  | String |
| **CamelGoogleSheetsSpreadsheetUrl** (consumer) Constant: [`SPREADSHEET_URL`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#SPREADSHEET_URL) | The URL of the spreadsheet. Set only when the whole spreadsheet is polled (range not set). |  | String |
| **CamelGoogleSheetsMajorDimension** (consumer) Constant: [`MAJOR_DIMENSION`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#MAJOR_DIMENSION) | The major dimension of the values of the range: ROWS or COLUMNS. |  | String |
| **CamelGoogleSheetsRange** (consumer) Constant: [`RANGE`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#RANGE) | The range the values cover, in A1 notation. |  | String |
| **CamelGoogleSheetsRangeIndex** (consumer) Constant: [`RANGE_INDEX`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#RANGE_INDEX) | The position of the range among the ranges of the poll, starting at 1. |  | int |
| **CamelGoogleSheetsValueIndex** (consumer) Constant: [`VALUE_INDEX`](https://javadoc.io/doc/org.apache.camel/camel-google-sheets/latest/org/apache/camel/component/google/sheets/stream/GoogleSheetsStreamConstants.html#VALUE_INDEX) | The position of the row (or column, by majorDimension) in its range, starting at 1. Set only with splitResults. |  | int |

## Message Body

The message body at each side of the Google Sheets Stream component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | 
One message per poll with the Spreadsheet, or, when range is set, one message per range with its ValueRange. splitResults with range gives one message per row (or column, by majorDimension) with the List of its values. The Spreadsheet and the ValueRange are GenericJson, which is also a Map of the JSON fields.

-   With `splitResults=true`: `list` or `pojo`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).