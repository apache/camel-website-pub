# Google Drive

The Google Drive component provides access to the [Google Drive file storage service](http://drive.google.com) via the [Google Drive API (v3)](https://developers.google.com/drive/api/reference/rest/v3).

Google Drive uses the [OAuth 2.0 protocol](https://developers.google.com/accounts/docs/OAuth2) for authenticating a Google account and authorizing access to user data. Before you can use this component, you will need to [create an account and generate OAuth credentials](https://developers.google.com/drive/web/auth/web-server). Credentials consist of a `clientId`, `clientSecret`, and a `refreshToken`. A handy resource for generating a long-lived `refreshToken` is the [OAuth playground](https://developers.google.com/oauthplayground).

In the case of a [service account](https://developers.google.com/identity/protocols/oauth2#serviceaccount), credentials consist of a JSON-file (serviceAccountKey). You can also use [delegation domain-wide authority](https://developers.google.com/identity/protocols/oauth2/service-account#delegatingauthority) (delegate) and one, several, or all possible [Drive API scopes](https://developers.google.com/drive/api/guides/api-specific-auth).

-   **Category**: File, Cloud, API
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-drive.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-drive.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`refreshToken`](#_endpoint_query_option_refreshToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-drive</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-drive-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-drive</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-drive` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

The GoogleDrive Component uses the following URI format:

```
google-drive:apiName/methodName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (33) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

> **Note**
> This is an API-based component, so per-call parameters can be supplied through `Camel`\-prefixed exchange headers in addition to the endpoint options. If the route consumes messages from untrusted producers, strip these internal headers at the trust boundary — for example with `removeHeaders("Camel*")` — before the message reaches this component, so that a sender cannot override the API call. See [the Camel security model](../../manual/security-model.md) for details. The credential options and the standard parameters `oauthToken`, `key`, `quotaUser`, `userIp` and `callback` of the Google API are never set on the request from options or headers: the client always calls the API with the credential of the endpoint.

## Usage

The endpoint is the API name and the method name, such as `drive-files/list`. The parameters of the method are endpoint options or headers with the `CamelGoogleDrive.` prefix. The following route lists the files that the credentials give access to:

```yaml
- route:
    from:
      uri: timer:drive
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: google-drive:drive-files/list
            parameters:
              clientId: "{{google.clientId}}"
              clientSecret: "{{google.clientSecret}}"
              refreshToken: "{{google.refreshToken}}"
              applicationName: camel-example
        - log:
            message: "Found ${body.files.size()} files"
```

### Downloading the content of a file

The methods return a model object, such as the `File` of `drive-files/get`, which holds the metadata of a file and not its content. These methods give the content of a file as the body:

-   `drive-files/export` exports a Google Workspace document, such as a Google Docs document, to the MIME type of the `mimeType` option, such as `text/plain` or `application/pdf`.
    
-   `drive-files/get` and `drive-revisions/get` download the content of a file that is stored in Drive, when the `CamelGoogleDrive.alt` header is set to `media`.
    

The body is then an `InputStream`, which holds the connection to Google Drive until it is read to the end or closed. In a route, stream caching (enabled by default) reads it into the stream cache before the next step: if nothing follows the google-drive step, read or close the body yourself. The consumer closes it when the exchange is done. The caller of a `ProducerTemplate` gets the stream and must close it.

The following route exports a Google Docs document as text and writes it to a file:

```yaml
- route:
    from:
      uri: timer:export
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: google-drive:drive-files/export
            parameters:
              fileId: "{{google.documentId}}"
              mimeType: text/plain
              clientId: "{{google.clientId}}"
              clientSecret: "{{google.clientSecret}}"
              refreshToken: "{{google.refreshToken}}"
              applicationName: camel-example
        - to:
            uri: file:target/export
            parameters:
              fileName: document.txt
```

And the following downloads a file that is stored in Drive:

```yaml
- route:
    from:
      uri: timer:download
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelGoogleDrive.alt
            expression:
              constant:
                expression: media
        - to:
            uri: google-drive:drive-files/get
            parameters:
              fileId: "{{google.fileId}}"
              clientId: "{{google.clientId}}"
              clientSecret: "{{google.clientSecret}}"
              refreshToken: "{{google.refreshToken}}"
              applicationName: camel-example
        - to:
            uri: file:target/download
            parameters:
              fileName: report.pdf
```

### Uploading a file

`drive-files/create` uploads a file. Convert the body of a file consumer to the Drive model class `com.google.api.services.drive.model.File`: the body is then the metadata of the new file, with the name of the file, and the `CamelGoogleDrive.mediaContent` header holds its content. The following route uploads the files of a directory:

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - convertBodyTo:
            type: com.google.api.services.drive.model.File
        - to:
            uri: google-drive:drive-files/create
            parameters:
              inBody: content
              clientId: "{{google.clientId}}"
              clientSecret: "{{google.clientSecret}}"
              refreshToken: "{{google.refreshToken}}"
              applicationName: camel-example
```

To upload into a folder, set the `parents` of the metadata to the id of the folder before the google-drive step, for example in a processor:

```java
exchange.getMessage().getBody(com.google.api.services.drive.model.File.class).setParents(List.of(folderId));
```

The folder must exist. A folder is a file with the MIME type `application/vnd.google-apps.folder`, which you can create with `drive-files/create` as well.

## More Information

For more information on the endpoints and options see API documentation at: [https://developers.google.com/drive/api/reference/rest/v3](https://developers.google.com/drive/api/reference/rest/v3)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Drive endpoint is configured using URI syntax:

```
google-drive:apiName/methodName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiName** (common) | 
**Required** The Google Drive API to use, such as drive-files or drive-permissions. Each API is a resource collection of the Drive client, for example drive-files calls the methods of Drive.Files.

Enum values:

-   DRIVE\_ABOUT
    
-   DRIVE\_CHANGES
    
-   DRIVE\_CHANNELS
    
-   DRIVE\_COMMENTS
    
-   DRIVE\_DRIVES
    
-   DRIVE\_FILES
    
-   DRIVE\_PERMISSIONS
    
-   DRIVE\_REPLIES
    
-   DRIVE\_REVISIONS
    
-   DRIVE\_TEAMDRIVES
    





 |  | GoogleDriveApiName |
| **methodName** (common) | 

**Required** The method of the selected API to call, such as list or get for drive-files.

Enum values:

-   copy
    
-   create
    
-   delete
    
-   download
    
-   emptyTrash
    
-   export
    
-   generateIds
    
-   get
    
-   getStartPageToken
    
-   hide
    
-   list
    
-   listLabels
    
-   modifyLabels
    
-   stop
    
-   unhide
    
-   update
    
-   watch
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The name of the application, which the client sends in the User-Agent header of each request, such as camel-google-drive/1.0. |  | String |
| **clientFactory** (common) | To use a custom GoogleDriveClientFactory to create the client. The default is BatchGoogleDriveClientFactory. |  | GoogleDriveClientFactory |
| **clientId** (common) | The OAuth 2.0 client ID of the application, used together with clientSecret. |  | String |
| **delegate** (common) | The email address of the user that the service account impersonates with domain-wide delegation. Used together with serviceAccountKey. |  | String |
| **inBody** (common) | Sets the name of a parameter to be passed in the exchange In Body. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes, which set the level of access to Google Drive, such as [https://www.googleapis.com/auth/drive](https://www.googleapis.com/auth/drive) (see the constants of DriveScopes). Separate several scopes with a comma. |  | String |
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
| **accessToken** (security) | The OAuth 2.0 access token, used together with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running applications. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used together with clientId and clientSecret. With it the client gets a new access token whenever the current one expires, which a long-running application needs. |  | String |
| **serviceAccountKey** (security) | The key of a service account in JSON format, to authenticate the application as that service account. The value is the location of the key file, loaded from the classpath by default (use the file: prefix for a file), or the key itself encoded in base64 with the base64: prefix. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-drive.`

All 15 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **applicationName** (common) | The name of the application, which the client sends in the User-Agent header of each request, such as camel-google-drive/1.0. |  | String |
| **clientId** (common) | The OAuth 2.0 client ID of the application, used together with clientSecret. |  | String |
| **configuration** (common) | To use the shared configuration. |  | GoogleDriveConfiguration |
| **delegate** (common) | The email address of the user that the service account impersonates with domain-wide delegation. Used together with serviceAccountKey. |  | String |
| **scopes** (common) | The OAuth 2.0 scopes, which set the level of access to Google Drive, such as [https://www.googleapis.com/auth/drive](https://www.googleapis.com/auth/drive) (see the constants of DriveScopes). Separate several scopes with a comma. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientFactory** (advanced) | To use a custom GoogleDriveClientFactory to create the client. The default is BatchGoogleDriveClientFactory. |  | GoogleDriveClientFactory |
| **proxyHost** (proxy) | The host name of the HTTP proxy server to connect to Google Drive through. Used together with proxyPort. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy server to connect to Google Drive through. Used together with proxyHost. |  | Integer |
| **accessToken** (security) | The OAuth 2.0 access token, used together with clientId and clientSecret. An access token typically expires after an hour, so set refreshToken for long-running applications. |  | String |
| **clientSecret** (security) | The OAuth 2.0 client secret of the application, used together with clientId. |  | String |
| **refreshToken** (security) | The OAuth 2.0 refresh token, used together with clientId and clientSecret. With it the client gets a new access token whenever the current one expires, which a long-running application needs. |  | String |
| **serviceAccountKey** (security) | The key of a service account in JSON format, to authenticate the application as that service account. The value is the location of the key file, loaded from the classpath by default (use the file: prefix for a file), or the key itself encoded in base64 with the base64: prefix. |  | String |

## API Parameters (10 APIs)

The Google Drive endpoint is an API-based component and has additional parameters based on which API name and API method is used. The API name and API method is located in the endpoint URI as the `apiName/methodName` path parameters:

```
google-drive:apiName/methodName
```

There are 10 API names as listed in the table below:

  
| API Name | Type | Description |
| --- | --- | --- |
| [**drive-about**](#_api_drive-about) | Both | The about collection of methods |
| [**drive-changes**](#_api_drive-changes) | Both | The changes collection of methods |
| [**drive-channels**](#_api_drive-channels) | Both | The channels collection of methods |
| [**drive-comments**](#_api_drive-comments) | Both | The comments collection of methods |
| [**drive-drives**](#_api_drive-drives) | Both | The drives collection of methods |
| [**drive-files**](#_api_drive-files) | Both | The files collection of methods |
| [**drive-permissions**](#_api_drive-permissions) | Both | The permissions collection of methods |
| [**drive-replies**](#_api_drive-replies) | Both | The replies collection of methods |
| [**drive-revisions**](#_api_drive-revisions) | Both | The revisions collection of methods |
| [**drive-teamdrives**](#_api_drive-teamdrives) | Both | The teamdrives collection of methods |

Each API is documented in the following sections to come.

### API: drive-about

**Both producer and consumer are supported**

The drive-about API is defined in the syntax as follows:

```none
google-drive:drive-about/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**get**](#_api_drive-about_method_get) |  | Gets information about the user, the user’s Drive, and system capabilities |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.About.Get get();
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-changes

**Both producer and consumer are supported**

The drive-changes API is defined in the syntax as follows:

```none
google-drive:drive-changes/methodName?[parameters]
```

The 3 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**getStartPageToken**](#_api_drive-changes_method_getStartPageToken) |  | Gets the starting pageToken for listing future changes |
| [**list**](#_api_drive-changes_method_list) |  | Lists the changes for a user or shared drive, one page per call |
| [**watch**](#_api_drive-changes_method_watch) |  | Subscribes to changes for a user |

#### Method getStartPageToken

Signatures:

-   com.google.api.services.drive.Drive.Changes.GetStartPageToken getStartPageToken();
    

The google-drive/getStartPageToken API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | The ID of the shared drive for which the starting pageToken for listing future changes from that shared drive will be returned | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **teamDriveId** | Deprecated: Use driveId instead | String |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Changes.List list(String pageToken);
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | The shared drive from which changes will be returned | String |
| **includeCorpusRemovals** | Whether changes should include the file resource if the file is still accessible by the user at the time of the request, even when a file was removed from the list of changes and there will be no further change entries for this file | Boolean |
| **includeItemsFromAllDrives** | Whether both My Drive and shared drive items should be included in results | Boolean |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **includeRemoved** | Whether to include changes indicating that items have been removed from the list of changes, for example by deletion or loss of access | Boolean |
| **includeTeamDriveItems** | Deprecated: Use includeItemsFromAllDrives instead | Boolean |
| **pageSize** | The maximum number of changes to return per page, default 100, at most 1000 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page. This should be set to the value of 'nextPageToken' from the previous response or to the response from the getStartPageToken method. | String |
| **restrictToMyDrive** | Whether to restrict the results to changes inside the My Drive hierarchy | Boolean |
| **spaces** | A comma-separated list of spaces to query within the corpora: drive or appDataFolder, default drive | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **teamDriveId** | Deprecated: Use driveId instead | String |

#### Method watch

Signatures:

-   com.google.api.services.drive.Drive.Changes.Watch watch(String pageToken, com.google.api.services.drive.model.Channel contentChannel);
    

The google-drive/watch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentChannel** | The notification channel to create, with its id, the type web\_hook and the address of the HTTPS URL that receives the notifications | Channel |
| **driveId** | The shared drive from which changes will be returned | String |
| **includeCorpusRemovals** | Whether changes should include the file resource if the file is still accessible by the user at the time of the request, even when a file was removed from the list of changes and there will be no further change entries for this file | Boolean |
| **includeItemsFromAllDrives** | Whether both My Drive and shared drive items should be included in results | Boolean |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **includeRemoved** | Whether to include changes indicating that items have been removed from the list of changes, for example by deletion or loss of access | Boolean |
| **includeTeamDriveItems** | Deprecated: Use includeItemsFromAllDrives instead | Boolean |
| **pageSize** | The maximum number of changes to return per page, default 100, at most 1000 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page. This should be set to the value of 'nextPageToken' from the previous response or to the response from the getStartPageToken method. | String |
| **restrictToMyDrive** | Whether to restrict the results to changes inside the My Drive hierarchy | Boolean |
| **spaces** | A comma-separated list of spaces to query within the corpora: drive or appDataFolder, default drive | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **teamDriveId** | Deprecated: Use driveId instead | String |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-channels

**Both producer and consumer are supported**

The drive-channels API is defined in the syntax as follows:

```none
google-drive:drive-channels/methodName?[parameters]
```

The 1 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**stop**](#_api_drive-channels_method_stop) |  | Stops watching resources through this channel |

#### Method stop

Signatures:

-   com.google.api.services.drive.Drive.Channels.Stop stop(com.google.api.services.drive.model.Channel contentChannel);
    

The google-drive/stop API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **contentChannel** | The channel to stop, with the id and resourceId of the channel that the watch method returned | Channel |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-comments

**Both producer and consumer are supported**

The drive-comments API is defined in the syntax as follows:

```none
google-drive:drive-comments/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drive-comments_method_create) |  | Creates a comment on a file; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**delete**](#_api_drive-comments_method_delete) |  | Deletes a comment |
| [**get**](#_api_drive-comments_method_get) |  | Gets a comment by ID; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**list**](#_api_drive-comments_method_list) |  | Lists a file’s comments, one page per call; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**update**](#_api_drive-comments_method_update) |  | Updates a comment with patch semantics; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Comments.Create create(String fileId, com.google.api.services.drive.model.Comment content);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The comment to create, with its content as plain text | Comment |
| **fileId** | The ID of the file | String |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Comments.Delete delete(String fileId, String commentId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **fileId** | The ID of the file | String |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Comments.Get get(String fileId, String commentId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **fileId** | The ID of the file | String |
| **includeDeleted** | Whether to return deleted comments | Boolean |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Comments.List list(String fileId);
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file | String |
| **includeDeleted** | Whether to include deleted comments | Boolean |
| **pageSize** | The maximum number of comments to return per page, default 20, at most 100 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |
| **startModifiedTime** | The minimum value of 'modifiedTime' for the result comments (RFC 3339 date-time) | String |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Comments.Update update(String fileId, String commentId, com.google.api.services.drive.model.Comment content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **content** | The comment fields to change, such as its content | Comment |
| **fileId** | The ID of the file | String |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-drives

**Both producer and consumer are supported**

The drive-drives API is defined in the syntax as follows:

```none
google-drive:drive-drives/methodName?[parameters]
```

The 7 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drive-drives_method_create) |  | Creates a shared drive |
| [**delete**](#_api_drive-drives_method_delete) |  | Permanently deletes a shared drive for which the user is an organizer |
| [**get**](#_api_drive-drives_method_get) |  | Gets a shared drive’s metadata by ID |
| [**hide**](#_api_drive-drives_method_hide) |  | Hides a shared drive from the default view |
| [**list**](#_api_drive-drives_method_list) |  | Lists the user’s shared drives, one page per call |
| [**unhide**](#_api_drive-drives_method_unhide) |  | Restores a shared drive to the default view |
| [**update**](#_api_drive-drives_method_update) |  | Updates the metadata for a shared drive |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Drives.Create create(String requestId, com.google.api.services.drive.model.Drive content);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The shared drive to create, with its name | Drive |
| **requestId** | An ID, such as a random UUID, that identifies this request for the idempotent creation of a shared drive; a repeated request with the same ID returns a 409 error instead of a duplicate | String |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Drives.Delete delete(String driveId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **allowItemDeletion** | Whether any items inside the shared drive should also be deleted; only supported when useDomainAdminAccess is also true | Boolean |
| **driveId** | The ID of the shared drive | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then the requester will be granted access if they are an administrator of the domain to which the shared drive belongs | Boolean |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Drives.Get get(String driveId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | The ID of the shared drive | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then the requester will be granted access if they are an administrator of the domain to which the shared drive belongs | Boolean |

#### Method hide

Signatures:

-   com.google.api.services.drive.Drive.Drives.Hide hide(String driveId);
    

The google-drive/hide API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | The ID of the shared drive | String |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Drives.List list();
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **pageSize** | Maximum number of shared drives to return per page, default 10, at most 100 | Integer |
| **pageToken** | Page token for shared drives | String |
| **q** | Query string for searching shared drives | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then all shared drives of the domain in which the requester is an administrator are returned | Boolean |

#### Method unhide

Signatures:

-   com.google.api.services.drive.Drive.Drives.Unhide unhide(String driveId);
    

The google-drive/unhide API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | The ID of the shared drive | String |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Drives.Update update(String driveId, com.google.api.services.drive.model.Drive content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The shared drive fields to change, with patch semantics | Drive |
| **driveId** | The ID of the shared drive | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then the requester will be granted access if they are an administrator of the domain to which the shared drive belongs | Boolean |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-files

**Both producer and consumer are supported**

The drive-files API is defined in the syntax as follows:

```none
google-drive:drive-files/methodName?[parameters]
```

The 13 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**copy**](#_api_drive-files_method_copy) |  | Creates a copy of a file and applies any requested updates with patch semantics |
| [**create**](#_api_drive-files_method_create) |  | Creates a file |
| [**delete**](#_api_drive-files_method_delete) |  | Permanently deletes a file owned by the user without moving it to the trash |
| [**download**](#_api_drive-files_method_download) |  | Starts a download of the content of a file as a long-running operation, valid for 24 hours; the endpoint returns the Operation, whose response has the downloadUri when done is true |
| [**emptyTrash**](#_api_drive-files_method_emptyTrash) |  | Permanently deletes all of the user’s trashed files |
| [**export**](#_api_drive-files_method_export) |  | Exports a Google Workspace document to the requested MIME type; the endpoint returns the content as an InputStream, at most 10 MB |
| [**generateIds**](#_api_drive-files_method_generateIds) |  | Generates a set of file IDs which can be provided in create or copy requests |
| [**get**](#_api_drive-files_method_get) |  | Gets a file’s metadata by ID, or its content as an InputStream when the header CamelGoogleDrive.alt is media |
| [**list**](#_api_drive-files_method_list) |  | Lists the user’s files, one page per call |
| [**listLabels**](#_api_drive-files_method_listLabels) |  | Lists the labels on a file, one page per call |
| [**modifyLabels**](#_api_drive-files_method_modifyLabels) |  | Modifies the set of labels applied to a file |
| [**update**](#_api_drive-files_method_update) |  | Updates a file’s metadata, content, or both |
| [**watch**](#_api_drive-files_method_watch) |  | Subscribes to changes to a file |

#### Method copy

Signatures:

-   com.google.api.services.drive.Drive.Files.Copy copy(String fileId, com.google.api.services.drive.model.File file);
    

The google-drive/copy API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **enforceSingleParent** | Deprecated: Copying files into multiple folders is no longer supported | Boolean |
| **file** | The metadata to apply to the copy with patch semantics, such as a new name or parents; may be an empty File | File |
| **fileId** | The ID of the file | String |
| **ignoreDefaultVisibility** | Whether to ignore the domain’s default visibility settings for the created file | Boolean |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **keepRevisionForever** | Whether to set the keepForever field in the new head revision | Boolean |
| **ocrLanguage** | A language hint for OCR processing during image import (ISO 639-1 code) | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Files.Create create(com.google.api.services.drive.model.File content);
    
-   com.google.api.services.drive.Drive.Files.Create create(com.google.api.services.drive.model.File content, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The metadata of the file to create, such as its name, mimeType and parents | File |
| **enforceSingleParent** | Deprecated: Creating files in multiple folders is no longer supported | Boolean |
| **ignoreDefaultVisibility** | Whether to ignore the domain’s default visibility settings for the created file | Boolean |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **keepRevisionForever** | Whether to set the keepForever field in the new head revision | Boolean |
| **mediaContent** | The content of the file to upload, such as a FileContent; without it only the metadata is created, for example a folder | AbstractInputStreamContent |
| **ocrLanguage** | A language hint for OCR processing during image import (ISO 639-1 code) | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **useContentAsIndexableText** | Whether to use the uploaded content as indexable text | Boolean |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Files.Delete delete(String fileId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **enforceSingleParent** | Deprecated: If an item isn’t in a shared drive and its last parent is deleted but the item itself isn’t, the item will be placed under its owner’s root | Boolean |
| **fileId** | The ID of the file | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |

#### Method download

Signatures:

-   com.google.api.services.drive.Drive.Files.Download download(String fileId);
    

The google-drive/download API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file to download | String |
| **mimeType** | The MIME type to download a Google Workspace document as; if not set, a default MIME type is used | String |
| **revisionId** | The ID of the revision to download; only for blob files, Google Docs and Google Sheets | String |

#### Method emptyTrash

Signatures:

-   com.google.api.services.drive.Drive.Files.EmptyTrash emptyTrash();
    

The google-drive/emptyTrash API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **driveId** | If set, empties the trash of the provided shared drive | String |
| **enforceSingleParent** | Deprecated: If an item isn’t in a shared drive and its last parent is deleted but the item itself isn’t, the item will be placed under its owner’s root | Boolean |

#### Method export

Signatures:

-   com.google.api.services.drive.Drive.Files.Export export(String fileId, String mimeType);
    

The google-drive/export API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file | String |
| **mimeType** | The MIME type to export the document to, such as text/plain or application/pdf; required | String |

#### Method generateIds

Signatures:

-   com.google.api.services.drive.Drive.Files.GenerateIds generateIds();
    

The google-drive/generateIds API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **count** | The number of IDs to return, default 10, at most 1000 | Integer |
| **space** | The space in which the IDs can be used to create files: drive or appDataFolder, default drive | String |
| **type** | The type of items which the IDs can be used for: files or shortcuts, default files; shortcuts only in the drive space | String |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Files.Get get(String fileId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **acknowledgeAbuse** | Whether the user is acknowledging the risk of downloading known malware or other abusive files; only applies when the header CamelGoogleDrive.alt is media | Boolean |
| **fileId** | The ID of the file | String |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Files.List list();
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **corpora** | The collections of items to which the query applies: user, domain, drive or allDrives, default user | String |
| **corpus** | Deprecated: use corpora instead | String |
| **driveId** | ID of the shared drive to search | String |
| **includeItemsFromAllDrives** | Whether both My Drive and shared drive items should be included in results | Boolean |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **includeTeamDriveItems** | Deprecated: Use includeItemsFromAllDrives instead | Boolean |
| **orderBy** | A comma-separated list of sort keys, such as folder, modifiedTime, name or createdTime, each optionally followed by desc for descending order | String |
| **pageSize** | The maximum number of files to return per page, default 100, at most 1000 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |
| **q** | A query for filtering the file results, in the Drive search syntax, for example name contains 'report' and trashed = false | String |
| **spaces** | A comma-separated list of spaces to query within the corpora: drive or appDataFolder, default drive | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **teamDriveId** | Deprecated: Use driveId instead | String |

#### Method listLabels

Signatures:

-   com.google.api.services.drive.Drive.Files.ListLabels listLabels(String fileId);
    

The google-drive/listLabels API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID for the file | String |
| **maxResults** | The maximum number of labels to return per page, default and at most 100 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |

#### Method modifyLabels

Signatures:

-   com.google.api.services.drive.Drive.Files.ModifyLabels modifyLabels(String fileId, com.google.api.services.drive.model.ModifyLabelsRequest modifyLabelsRequest);
    

The google-drive/modifyLabels API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file to which the labels belong | String |
| **modifyLabelsRequest** | The label modifications to apply to the file | ModifyLabelsRequest |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Files.Update update(String fileId, com.google.api.services.drive.model.File file);
    
-   com.google.api.services.drive.Drive.Files.Update update(String fileId, com.google.api.services.drive.model.File file, com.google.api.client.http.AbstractInputStreamContent mediaContent);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **addParents** | A comma-separated list of parent IDs to add | String |
| **enforceSingleParent** | Deprecated: Adding files to multiple folders is no longer supported | Boolean |
| **file** | The file metadata to change, with patch semantics: only the fields that are set are changed | File |
| **fileId** | The ID of the file | String |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **keepRevisionForever** | Whether to set the keepForever field in the new head revision | Boolean |
| **mediaContent** | The new content of the file; without it only the metadata is updated | AbstractInputStreamContent |
| **ocrLanguage** | A language hint for OCR processing during image import (ISO 639-1 code) | String |
| **removeParents** | A comma-separated list of parent IDs to remove | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **useContentAsIndexableText** | Whether to use the uploaded content as indexable text | Boolean |

#### Method watch

Signatures:

-   com.google.api.services.drive.Drive.Files.Watch watch(String fileId, com.google.api.services.drive.model.Channel channel);
    

The google-drive/watch API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **acknowledgeAbuse** | Whether the user is acknowledging the risk of downloading known malware or other abusive files; only applies when the header CamelGoogleDrive.alt is media | Boolean |
| **channel** | The notification channel to create, with its id, the type web\_hook and the address of the HTTPS URL that receives the notifications | Channel |
| **fileId** | The ID of the file | String |
| **includeLabels** | A comma-separated list of IDs of labels to include in the labelInfo part of the response | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-permissions

**Both producer and consumer are supported**

The drive-permissions API is defined in the syntax as follows:

```none
google-drive:drive-permissions/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drive-permissions_method_create) |  | Creates a permission for a file or shared drive |
| [**delete**](#_api_drive-permissions_method_delete) |  | Deletes a permission |
| [**get**](#_api_drive-permissions_method_get) |  | Gets a permission by ID |
| [**list**](#_api_drive-permissions_method_list) |  | Lists a file’s or shared drive’s permissions, one page per call |
| [**update**](#_api_drive-permissions_method_update) |  | Updates a permission with patch semantics |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Permissions.Create create(String fileId, com.google.api.services.drive.model.Permission content);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The permission to create, with its role, its type and the emailAddress or domain of the grantee | Permission |
| **emailMessage** | A plain text custom message to include in the notification email | String |
| **enforceExpansiveAccess** | Whether the request should enforce expansive access rules; deprecated by Google, all requests use the expansive access rules | Boolean |
| **enforceSingleParent** | Deprecated: See moveToNewOwnersRoot for details | Boolean |
| **fileId** | The ID of the file or shared drive | String |
| **moveToNewOwnersRoot** | Whether to move the item to the My Drive root of the new owner and remove its prior parents when the ownership is transferred; only for items not in a shared drive | Boolean |
| **sendNotificationEmail** | Whether to send a notification email when sharing to users or groups; default true for users and groups, and not allowed for other requests | Boolean |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **transferOwnership** | Whether to transfer ownership to the specified user and downgrade the current owner to a writer; must be true when giving the owner role | Boolean |
| **useDomainAdminAccess** | Issue the request as a domain administrator | Boolean |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Permissions.Delete delete(String fileId, String permissionId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **enforceExpansiveAccess** | Whether the request should enforce expansive access rules; deprecated by Google, all requests use the expansive access rules | Boolean |
| **fileId** | The ID of the file or shared drive | String |
| **permissionId** | The ID of the permission | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **useDomainAdminAccess** | Issue the request as a domain administrator | Boolean |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Permissions.Get get(String fileId, String permissionId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file | String |
| **permissionId** | The ID of the permission | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **useDomainAdminAccess** | Issue the request as a domain administrator | Boolean |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Permissions.List list(String fileId);
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file or shared drive | String |
| **includePermissionsForView** | Specifies which additional view’s permissions to include in the response; only published is supported | String |
| **pageSize** | The maximum number of permissions to return per page | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **useDomainAdminAccess** | Issue the request as a domain administrator | Boolean |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Permissions.Update update(String fileId, String permissionId, com.google.api.services.drive.model.Permission content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The permission fields to change, such as the role | Permission |
| **enforceExpansiveAccess** | Whether the request should enforce expansive access rules; deprecated by Google, all requests use the expansive access rules | Boolean |
| **fileId** | The ID of the file or shared drive | String |
| **permissionId** | The ID of the permission | String |
| **removeExpiration** | Whether to remove the expiration date | Boolean |
| **supportsAllDrives** | Whether the requesting application supports both My Drives and shared drives | Boolean |
| **supportsTeamDrives** | Deprecated: Use supportsAllDrives instead | Boolean |
| **transferOwnership** | Whether to transfer ownership to the specified user and downgrade the current owner to a writer; must be true when giving the owner role | Boolean |
| **useDomainAdminAccess** | Issue the request as a domain administrator | Boolean |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-replies

**Both producer and consumer are supported**

The drive-replies API is defined in the syntax as follows:

```none
google-drive:drive-replies/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drive-replies_method_create) |  | Creates a reply to a comment; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**delete**](#_api_drive-replies_method_delete) |  | Deletes a reply |
| [**get**](#_api_drive-replies_method_get) |  | Gets a reply by ID; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**list**](#_api_drive-replies_method_list) |  | Lists a comment’s replies, one page per call; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |
| [**update**](#_api_drive-replies_method_update) |  | Updates a reply with patch semantics; the Drive API requires the fields parameter, set as the header CamelGoogleDrive.fields, for example \* |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Replies.Create create(String fileId, String commentId, com.google.api.services.drive.model.Reply content);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **content** | The reply to create, with its content as plain text, or an action such as resolve | Reply |
| **fileId** | The ID of the file | String |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Replies.Delete delete(String fileId, String commentId, String replyId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **fileId** | The ID of the file | String |
| **replyId** | The ID of the reply | String |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Replies.Get get(String fileId, String commentId, String replyId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **fileId** | The ID of the file | String |
| **includeDeleted** | Whether to return deleted replies | Boolean |
| **replyId** | The ID of the reply | String |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Replies.List list(String fileId, String commentId);
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **fileId** | The ID of the file | String |
| **includeDeleted** | Whether to include deleted replies | Boolean |
| **pageSize** | The maximum number of replies to return per page, default 20, at most 100 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Replies.Update update(String fileId, String commentId, String replyId, com.google.api.services.drive.model.Reply content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **commentId** | The ID of the comment | String |
| **content** | The reply fields to change, such as its content | Reply |
| **fileId** | The ID of the file | String |
| **replyId** | The ID of the reply | String |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-revisions

**Both producer and consumer are supported**

The drive-revisions API is defined in the syntax as follows:

```none
google-drive:drive-revisions/methodName?[parameters]
```

The 4 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**delete**](#_api_drive-revisions_method_delete) |  | Permanently deletes a file version |
| [**get**](#_api_drive-revisions_method_get) |  | Gets a revision’s metadata by ID, or its content as an InputStream when the header CamelGoogleDrive.alt is media |
| [**list**](#_api_drive-revisions_method_list) |  | Lists a file’s revisions, one page per call |
| [**update**](#_api_drive-revisions_method_update) |  | Updates a revision with patch semantics |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Revisions.Delete delete(String fileId, String revisionId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file | String |
| **revisionId** | The ID of the revision | String |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Revisions.Get get(String fileId, String revisionId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **acknowledgeAbuse** | Whether the user is acknowledging the risk of downloading known malware or other abusive files; only applies when the header CamelGoogleDrive.alt is media | Boolean |
| **fileId** | The ID of the file | String |
| **revisionId** | The ID of the revision | String |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Revisions.List list(String fileId);
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **fileId** | The ID of the file | String |
| **pageSize** | The maximum number of revisions to return per page, default 200, at most 1000 | Integer |
| **pageToken** | The token for continuing a previous list request on the next page | String |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Revisions.Update update(String fileId, String revisionId, com.google.api.services.drive.model.Revision content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The revision fields to change, such as keepForever or published | Revision |
| **fileId** | The ID of the file | String |
| **revisionId** | The ID of the revision | String |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

### API: drive-teamdrives

**Both producer and consumer are supported**

The drive-teamdrives API is defined in the syntax as follows:

```none
google-drive:drive-teamdrives/methodName?[parameters]
```

The 5 method(s) is(are) listed in the table below, followed by detailed syntax for each method. (API methods can have a shorthand _alias_ name which can be used in the syntax instead of the name)

  
| Method | Alias | Description |
| --- | --- | --- |
| [**create**](#_api_drive-teamdrives_method_create) |  | Deprecated: use drive-drives/create instead |
| [**delete**](#_api_drive-teamdrives_method_delete) |  | Deprecated: use drive-drives/delete instead |
| [**get**](#_api_drive-teamdrives_method_get) |  | Deprecated: use drive-drives/get instead |
| [**list**](#_api_drive-teamdrives_method_list) |  | Deprecated: use drive-drives/list instead |
| [**update**](#_api_drive-teamdrives_method_update) |  | Deprecated: use drive-drives/update instead |

#### Method create

Signatures:

-   com.google.api.services.drive.Drive.Teamdrives.Create create(String requestId, com.google.api.services.drive.model.TeamDrive content);
    

The google-drive/create API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The Team Drive to create, with its name | TeamDrive |
| **requestId** | An ID, such as a random UUID, that identifies this request for the idempotent creation of a Team Drive; a repeated request with the same ID returns a 409 error instead of a duplicate | String |

#### Method delete

Signatures:

-   com.google.api.services.drive.Drive.Teamdrives.Delete delete(String teamDriveId);
    

The google-drive/delete API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **teamDriveId** | The ID of the Team Drive | String |

#### Method get

Signatures:

-   com.google.api.services.drive.Drive.Teamdrives.Get get(String teamDriveId);
    

The google-drive/get API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **teamDriveId** | The ID of the Team Drive | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then the requester will be granted access if they are an administrator of the domain to which the Team Drive belongs | Boolean |

#### Method list

Signatures:

-   com.google.api.services.drive.Drive.Teamdrives.List list();
    

The google-drive/list API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **pageSize** | Maximum number of Team Drives to return, default 10, at most 100 | Integer |
| **pageToken** | Page token for Team Drives | String |
| **q** | Query string for searching Team Drives | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then all Team Drives of the domain in which the requester is an administrator are returned | Boolean |

#### Method update

Signatures:

-   com.google.api.services.drive.Drive.Teamdrives.Update update(String teamDriveId, com.google.api.services.drive.model.TeamDrive content);
    

The google-drive/update API method has the parameters listed in the table below:

  
| Parameter | Description | Type |
| --- | --- | --- |
| **content** | The Team Drive fields to change, with patch semantics | TeamDrive |
| **teamDriveId** | The ID of the Team Drive | String |
| **useDomainAdminAccess** | Issue the request as a domain administrator; if set to true, then the requester will be granted access if they are an administrator of the domain to which the Team Drive belongs | Boolean |

In addition to the parameters above, the google-drive API can also use any of the [Query Parameters](#_query_parameters).

Any of the parameters can be provided in either the endpoint URI, or dynamically in a message header. The message header name must be of the format `CamelGoogleDrive.parameter`. The `inBody` parameter overrides message header, i.e., the endpoint parameter `inBody=myParameterNameHere` would override a `CamelGoogleDrive.myParameterNameHere` header.

## Message Headers

The Google Drive component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleDrive.** (common) Constant: [`PROPERTY_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-google-drive/latest/org/apache/camel/component/google/drive/internal/GoogleDriveConstants.html#PROPERTY_PREFIX) | The prefix of the headers that carry the parameters of the API method and of its request: the header CamelGoogleDrive.fileId holds the fileId parameter, and CamelGoogleDrive.alt set to media gives the content of a file with drive-files/get and drive-revisions/get. |  | Object |
| **CamelGoogleDrive.content** (producer) Constant: [`CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-google-drive/latest/org/apache/camel/component/google/drive/internal/GoogleDriveConstants.html#CONTENT) | The metadata of the file to upload, which is the content parameter of drive-files/create. Converting the body of a file consumer to com.google.api.services.drive.model.File sets it, with the name of the file. |  | File |
| **CamelGoogleDrive.mediaContent** (producer) Constant: [`MEDIA_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-google-drive/latest/org/apache/camel/component/google/drive/internal/GoogleDriveConstants.html#MEDIA_CONTENT) | The content of the file to upload, which is the mediaContent parameter of drive-files/create and drive-files/update. Converting the body of a file consumer to com.google.api.services.drive.model.File sets it, with the content of the file. |  | AbstractInputStreamContent |

## Message Body

The message body at each side of the Google Drive component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `stream` | One message per poll with the return value of the method: a Google Drive model object, such as the FileList of drive-files/list, which is one message and not split per file, or the exported content as an InputStream for drive-files/export, which is closed when the exchange is done. The model classes are GenericJson, which is also a Map of the JSON fields. |
| **Producer input** | `any` | The body is used only when inBody names a parameter of the method, and must then be of the type of that parameter: a File for content of drive-files/create, or text for fileId. JSON text or a Map is not turned into a model object: build it first. To upload a file, convertBodyTo com.google.api.services.drive.model.File after a file consumer: it also sets the CamelGoogleDrive.content and CamelGoogleDrive.mediaContent headers, so drive-files/create sends the content of the file. Without inBody the arguments come from the options and the CamelGoogleDrive. headers.
Not known when `inBody` is set.

 |
| **Producer output** | `pojo`, `stream` or `null` | The return value of the method: a Google Drive model object, such as the File of drive-files/create and drive-files/get or the FileList of drive-files/list; null for the methods without a response, such as the deletes and drive-files/emptyTrash. The content of a file is an InputStream: the exported content of drive-files/export, and the content of drive-files/get and drive-revisions/get with the CamelGoogleDrive.alt header set to media. The stream holds the connection until it is read to the end or closed: stream caching reads it before the next step of a route. The model classes are GenericJson, which is also a Map of the JSON fields. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).