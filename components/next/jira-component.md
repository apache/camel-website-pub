# Jira

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The JIRA component interacts with the JIRA API by encapsulating Atlassian’s [REST Java Client for JIRA](https://bitbucket.org/atlassian/jira-rest-java-client/src/master/). It currently provides polling for new issues and new comments. It is also able to create new issues, add comments, change issues, add/remove watchers, add attachment and transition the state of an issue.

Rather than webhooks, this endpoint relies on simple polling. Reasons include:

-   Concern for reliability/stability
    
-   The types of payloads we’re polling aren’t typically large (plus, paging is available in the API)
    
-   The need to support apps running somewhere not publicly accessible where a webhook would fail
    

Note that the JIRA API is fairly expansive. Therefore, this component could be easily expanded to provide additional interactions.

-   **Category**: Document
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 6 seconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/jira.md), [Quarkus](../../camel-quarkus/next/reference/extensions/jira.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`consumerKey`](#_endpoint_query_option_consumerKey), [`password`](#_endpoint_query_option_password), [`privateKey`](#_endpoint_query_option_privateKey) and [2 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jira</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jira-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jira</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-jira` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

> **Note**
> Atlassian does not release their JIRA Java client to Maven Central. Therefore, when using `camel-jira` then the `pom.xml` has included Maven repository to the following URL: `[https://packages.atlassian.com/maven-external](https://packages.atlassian.com/maven-external)`.
>
> Keep this in mind as Maven will then use this repository to download the JIRA client (and potentially other JARs). Which allows Atlassian to track these downloads by their servers.

## URI format

```
jira://type[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (33) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (20) | [Message Body](#_generated_body)

The Jira type accepts the following operations:

For consumers:

-   newIssues: retrieve only new issues after the route is started
    
-   newComments: retrieve only new comments after the route is started
    
-   watchUpdates: retrieve only updated fields/issues based on provided jql
    

For producers:

-   addIssue: add an issue
    
-   addComment: add a comment on a given issue
    
-   attach: add an attachment on a given issue
    
-   deleteIssue: delete a given issue
    
-   updateIssue: update fields of a given issue
    
-   transitionIssue: transition a status of a given issue
    
-   watchers: add/remove watchers of a given issue
    

As Jira is fully customizable, you must ensure the field IDs exist for the project and workflow, as they can change between different Jira servers.

## Usage

### Client Factory

You can bind the `JiraRestClientFactory` with name **JiraRestClientFactory** in the registry to have it automatically set in the Jira endpoint.

### Authentication

Camel-jira supports the following forms of authentication:

-   [Basic Authentication](https://developer.atlassian.com/cloud/jira/platform/jira-rest-api-basic-authentication/)
    
-   [OAuth 3 legged authentication](https://developer.atlassian.com/cloud/jira/platform/jira-rest-api-oauth-authentication/)
    
-   [Personal Token](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html)\*
    

We recommend using OAuth or Personal token whenever possible, as it provides the best security for your users and system.

#### Basic authentication requirements:

-   A username and a password.
    

#### OAuth authentication requirements:

Follow the tutorial in [Jira OAuth documentation](https://developer.atlassian.com/cloud/jira/platform/jira-rest-api-oauth-authentication/) to generate the client private key, consumer key, verification code and access token.

-   a private key, generated locally on your system.
    
-   A verification code, generated by Jira server.
    
-   The consumer key, set in the Jira server settings.
    
-   An access token, generated by Jira server.
    

#### Personal access token authentication requirements:

Follow the tutorial to generate the [Personal Token](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html).

-   You have to set only the personal token in the `access-token` parameter.
    

### JQL

The JQL URI option is used by both consumer endpoints. Theoretically, items like the "project key", etc. could be URI options themselves. However, by requiring the use of JQL, the consumers become much more flexible and powerful.

At the bare minimum, the consumers will require the following:

```
jira://[type]?[required options]&jql=project=[project key]
```

One important thing to note is that the newIssues consumer will automatically set the JQL as:

-   append `ORDER BY created DESC` to your JQL
    
-   prepend `created > latestIssueCreationDate` to retrieve issues added after the camel route was started.
    

This is in order to optimize startup processing, rather than having to index every single issue in the project.

Each poll reads every page of that search, so the issues created since the previous poll are consumed also when there are more than `maxResults` of them (for example after Jira was unreachable for a while); `maxResults` is then the page size of the search (at most 50). There is no upper bound: after a long outage or a large import, one poll reads all the new issues, one search request per page, keeps them in memory and routes them as one batch. On Jira Cloud the pages are read with the next page token of the search, as Jira Cloud cannot page by start index. The search of Jira Cloud is eventually consistent, so a new issue can become searchable only after a newer one: when a poll has already consumed the newer one, the late issue is not consumed.

Another note is that, similarly, the newComments consumer will have to index every single issue **and** comment on the project. Therefore, for large projects, it’s **vital** to optimize the JQL expression as much as possible. For example, the JIRA Toolkit Plugin includes a `"Number of comments"` custom field use `'"Number of comments" > 0'` in your query. Also try to minimize based on state (`status=Open`), increase the polling delay, etc. Example:

```
jira://[type]?[required options]&jql=RAW(project=[project key] AND status in (Open, \"Coding In Progress\") AND \"Number of comments\">0)"
```

### Examples

The Jira server and the credentials are component options, for example in `application.properties`:

```properties
camel.component.jira.jira-url = https://jira.example.com
camel.component.jira.username = {{env:JIRA_USERNAME}}
camel.component.jira.password = {{env:JIRA_PASSWORD}}
```

The following route polls the new open issues of a project every minute. The body is the `Issue`:

```yaml
- route:
    from:
      uri: jira:newIssues
      parameters:
        jql: "RAW(project=CAMEL AND status=Open)"
        delay: 60000
      steps:
        - log:
            message: "New issue ${body.key}: ${body.summary}"
```

The following route creates an issue. The message body is the description, and the body after the call is the created `Issue`:

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - setHeader:
            name: CamelJiraIssueProjectKey
            expression:
              constant:
                expression: CAMEL
        - setHeader:
            name: CamelJiraIssueTypeName
            expression:
              constant:
                expression: Bug
        - setHeader:
            name: CamelJiraIssueSummary
            expression:
              simple:
                expression: "Order ${header.orderId} failed"
        - to:
            uri: jira:addIssue
        - log:
            message: "Created ${body.key}"
```

### Operations

See a list of required headers to set when using the Jira operations. The author field for the producers is automatically set to the authenticated user on the Jira side.

If any required field is not set, then an IllegalArgumentException is throw.

There are operations that requires `id` for fields such as the issue type, priority, transition. Check the valid `id` on your jira project as they may differ on a jira installation and project workflow.

### AddIssue

Required:

-   `CamelJiraIssueProjectKey`: The project key, example: CAMEL, HHH, MYP.
    
-   `CamelJiraIssueTypeId` or `CamelJiraIssueTypeName`: The `id` of the issue type or the name of the issue type, you can see the valid list in `http://jira_server/rest/api/2/issue/createmeta?projectKeys=SAMPLE_KEY`.
    
-   `CamelJiraIssueSummary`: The summary of the issue.
    

Optional:

-   `CamelJiraIssueAssignee`: the assignee user
    
-   `CamelJiraIssueAssigneeId`: the assignee user id
    
-   `CamelJiraIssuePriorityId` or `CamelJiraIssuePriorityName`: The priority of the issue, you can see the valid list in `http://jira_server/rest/api/2/priority`.
    
-   `CamelJiraIssueComponents`: A list of string with the valid component names.
    
-   `CamelJiraIssueWatchersAdd`: A list of strings with the usernames (or id) to add to the watcher list.
    
-   The exchange body is used as the issue description.
    

### AddComment

Required:

-   `CamelJiraIssueKey`: The issue key identifier.
    
-   the body of the exchange is the text of the comment.
    

### Attach

Only one file should attach per invocation.

Required:

-   `CamelJiraIssueKey`: The issue key identifier.
    
-   the body of the exchange is the file to attach: a `File`, the file of the file consumer, or text, bytes or a stream, named by the `CamelFileName` header
    

### DeleteIssue

Required:

-   `CamelJiraIssueKey`: The issue key identifier.
    

### TransitionIssue

Required:

-   `CamelJiraIssueKey`: The issue key identifier.
    
-   `CamelJiraIssueTransitionId`: The issue transition `id`.
    

Optional:

-   the body of the exchange is a comment to add to the issue after the transition.
    

### UpdateIssue

-   `CamelJiraIssueKey`: The issue key identifier.
    
-   `CamelJiraIssueTypeId` or `CamelJiraIssueTypeName`: The `id` of the issue type or the name of the issue type, you can see the valid list in `http://jira_server/rest/api/2/issue/createmeta?projectKeys=SAMPLE_KEY`.
    
-   `CamelJiraIssueSummary`: The summary of the issue.
    
-   `CamelJiraIssueAssignee`: the assignee user
    
-   `CamelJiraIssueAssigneeId`: the assignee user id
    
-   `CamelJiraIssuePriorityId` or `CamelJiraIssuePriorityName`: The priority of the issue, you can see the valid list in `http://jira_server/rest/api/2/priority`.
    
-   `CamelJiraIssueComponents`: A list of string with the valid component names.
    
-   The exchange body is used as the issue description.
    

### Watcher

-   `CamelJiraIssueKey`: The issue key identifier.
    
-   `CamelJiraIssueWatchersAdd`: A list of strings with the usernames (or id) to add to the watcher list.
    
-   `CamelJiraIssueWatchersRemove`: A list of strings with the usernames to remove from the watcher list.
    

### WatchUpdates (consumer)

-   `watchedFields` Comma separated list of fields to watch for changes i.e. `Status,Priority,Assignee,Components` etc.
    
-   `sendOnlyUpdatedField` By default, only the changed field is sent as the body.
    

All messages also contain the following headers that add additional info about the change:

-   `issueKey`: Key of the updated issue
    
-   `changed`: name of the updated field (i.e., Status)
    
-   `watchedIssues`: list of all issue keys that are watched in the time of update
    

### JSON data type transformer

The `jira:application-json` data type transformer converts Jira payloads to JSON strings. It accepts:

-   An `Issue` body: serializes it as a JSON object with the key, summary, description, status, priority, issue type, assignee, reporter, creation and update dates (ISO-8601), labels and components.
    
-   A `Comment` body: serializes it as a JSON object with the id, body, author display name, creation and update dates (ISO-8601).
    
-   A `List` or `Iterable` of `Issue` or of `Comment` (such as the comments of `fetchComments`): serializes each element and wraps them in a JSON array. An empty `List` or `Iterable` gives `[]`, including an empty collection of another type (such as the components of an issue when `watchUpdates` reports that they were cleared).
    
-   A `null`, `String` or `byte[]` body, a list with mixed elements, or any other body (such as the `Status`, `BasicPriority` or `User` that `watchUpdates` sends when `sendOnlyUpdatedField=true`): passes through unchanged, and the transformer does not set a `Content-Type` header.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

The `assignee` and `reporter` fields are JSON objects with the `displayName` and `emailAddress` of the user, or `null` when the issue is unassigned or has no reporter. `emailAddress` can be `null` on Jira Cloud, where the email address of a user is private by default. The `author` of a comment is the display name of the author, or `null` when the comment has no author. `labels` and `components` are JSON arrays, empty when the issue has none. The order of `labels` is the iteration order of the `Set` that the Jira client returns, so it is not guaranteed. All fields are always present; a field without a value is `null`.

```yaml
- route:
    from:
      uri: jira://newIssues?jiraUrl=...
      steps:
        - transformDataType:
            toType: jira:application-json
        - log:
            message: "JSON issue: ${body}"
```

For example, an issue produces:

```json
{"key":"CAMEL-1","summary":"Add JSON transformer","description":"Transform Jira payloads to JSON","status":"Open","priority":"Major","issuetype":"New Feature","assignee":{"displayName":"Jane Doe","emailAddress":"jane@example.com"},"reporter":{"displayName":"Alice Smith","emailAddress":"alice@example.com"},"created":"2026-01-15T10:30:00.000Z","updated":"2026-02-20T14:45:30.123Z","labels":["json"],"components":["camel-jira"]}
```

and a comment produces:

```json
{"id":10001,"body":"Looks good to me","author":"Jane Doe","created":"2026-01-15T10:30:00.000Z","updated":"2026-02-20T14:45:30.123Z"}
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Jira endpoint is configured using URI syntax:

```
jira:type
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **type** (common) | 
**Required** The operation of the endpoint, case-insensitive. The consumer types are newIssues, newComments and watchUpdates. The producer types are addIssue, addComment, addIssueLink, addWorkLog, attach, deleteIssue, fetchComments, fetchIssue, transitionIssue, updateIssue and watchers.

Enum values:

-   ADDCOMMENT
    
-   ADDISSUE
    
-   ATTACH
    
-   DELETEISSUE
    
-   NEWISSUES
    
-   NEWCOMMENTS
    
-   WATCHUPDATES
    
-   UPDATEISSUE
    
-   TRANSITIONISSUE
    
-   WATCHERS
    
-   ADDISSUELINK
    
-   ADDWORKLOG
    
-   FETCHISSUE
    
-   FETCHCOMMENTS
    





 |  | JiraType |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **jiraUrl** (common) | **Required** The URL of the Jira server, for example [https://jira.example.com](https://jira.example.com), to which the component sends its REST API requests. |  | String |
| **jql** (consumer) | The JQL query that selects the issues that the consumer reads, for example project=CAMEL AND status=Open. The newIssues consumer adds a condition on the creation date and ORDER BY created DESC to it, so the query must not have an ORDER BY clause. Wrap the query in RAW() so that Camel does not decode it, for example RAW(project in (MYP, COM) AND resolution = Unresolved). The consumers require it. |  | String |
| **maxResults** (consumer) | The maximum number of issues that the consumer reads from the JQL search in one poll, or no limit if 0 or less: newComments reads the comments of these issues, and watchUpdates watches them. The newIssues consumer reads every issue created since its previous poll and uses this value as the page size of the search, at most 50. | 50 | Integer |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **sendOnlyUpdatedField** (consumer) | Whether the watchUpdates consumer sends only the new value of the changed field as the body, for example a Status, or null when the field was cleared. If false, the body is the whole updated Issue. Either way, the consumer sends one message per watched field that changed. | true | boolean |
| **watchedFields** (consumer) | The comma-separated list of the issue fields that the watchUpdates consumer watches for changes. Each name is the name of a getter of com.atlassian.jira.rest.client.api.domain.Issue without the get prefix, case-sensitive, for example Status, Priority, Summary or Assignee. The consumer fails to start if a name is not such a getter. | Status,Priority | String |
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
| **delay** (scheduler) | The time between two polls of the consumer, in milliseconds unless the timeUnit option sets another unit. The producer does not use it. | 6000 | Integer |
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
| **accessToken** (security) | The access token. If none of the consumerKey, privateKey and verificationCode options is set, the component sends it as a personal access token in a Bearer Authorization header. Otherwise it is the OAuth 1.0a access token. Not used when the username option is set. |  | String |
| **consumerKey** (security) | The consumer key of the OAuth 1.0a application link in Jira, for OAuth authentication with the privateKey, verificationCode and accessToken options. Not used when the username option is set. |  | String |
| **password** (security) | The password for basic authentication, or an API token on Jira Cloud. Only used when the username option is set. |  | String |
| **privateKey** (security) | The RSA private key of the OAuth 1.0a consumer, as Base64-encoded PKCS#8 without the PEM header and footer. The component signs each request with it (RSA-SHA1), for OAuth authentication. Not used when the username option is set. |  | String |
| **username** (security) | The username for basic authentication, which is the email address of the account on Jira Cloud. If set, the component uses basic authentication with the password option, and does not use the accessToken and OAuth options. |  | String |
| **verificationCode** (security) | The OAuth 1.0a verification code (oauth\_verifier) that Jira showed when the user authorized the request token, for OAuth authentication with the consumerKey, privateKey and accessToken options. Not used when the username option is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.jira.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **jiraUrl** (common) | **Required** The URL of the Jira server, for example [https://jira.example.com](https://jira.example.com), to which the component sends its REST API requests. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The shared configuration of the endpoints, as an org.apache.camel.component.jira.JiraConfiguration. Each endpoint starts from a copy of it, and the options of the endpoint override the copy. |  | JiraConfiguration |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **delay** (scheduler) | The time between two polls of the consumer, in milliseconds unless the timeUnit option sets another unit. The producer does not use it. | 6000 | Integer |
| **accessToken** (security) | The access token. If none of the consumerKey, privateKey and verificationCode options is set, the component sends it as a personal access token in a Bearer Authorization header. Otherwise it is the OAuth 1.0a access token. Not used when the username option is set. |  | String |
| **consumerKey** (security) | The consumer key of the OAuth 1.0a application link in Jira, for OAuth authentication with the privateKey, verificationCode and accessToken options. Not used when the username option is set. |  | String |
| **password** (security) | The password for basic authentication, or an API token on Jira Cloud. Only used when the username option is set. |  | String |
| **privateKey** (security) | The RSA private key of the OAuth 1.0a consumer, as Base64-encoded PKCS#8 without the PEM header and footer. The component signs each request with it (RSA-SHA1), for OAuth authentication. Not used when the username option is set. |  | String |
| **username** (security) | The username for basic authentication, which is the email address of the account on Jira Cloud. If set, the component uses basic authentication with the password option, and does not use the accessToken and OAuth options. |  | String |
| **verificationCode** (security) | The OAuth 1.0a verification code (oauth\_verifier) that Jira showed when the user authorized the request token, for OAuth authentication with the consumerKey, privateKey and accessToken options. Not used when the username option is set. |  | String |

## Message Headers

The Jira component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJiraIssueAssigneeId** (producer) Constant: [`ISSUE_ASSIGNEE_ID`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_ASSIGNEE_ID) | The ID of the user to assign the issue to, which is the account ID on Jira Cloud, for addIssue and updateIssue. Not used when the CamelJiraIssueAssignee header is set. |  | String |
| **CamelJiraIssueAssignee** (producer) Constant: [`ISSUE_ASSIGNEE`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_ASSIGNEE) | The username of the user to assign the issue to, for addIssue and updateIssue. Jira Cloud identifies users by account ID instead, so use the CamelJiraIssueAssigneeId header there. |  | String |
| **CamelJiraIssueComponents** (producer) Constant: [`ISSUE_COMPONENTS`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_COMPONENTS) | The comma-separated list of the names of the project components to set on the issue, for addIssue and updateIssue. For updateIssue, the list replaces the components of the issue. |  | String |
| **CamelJiraIssueChanged** (consumer) Constant: [`ISSUE_CHANGED`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_CHANGED) | The name of the watched field that changed, as written in the watchedFields option, for example Status. The watchUpdates consumer sets it. |  | String |
| **CamelJiraIssueKey** (common) Constant: [`ISSUE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_KEY) | The key of the issue, for example CAMEL-1234. Required by every producer type except addIssue and addIssueLink. The producers accept an issue key (a project key that starts with a letter and has letters, digits or underscores, a dash and a number) or a numeric issue id, and fail the exchange for any other value. The watchUpdates consumer sets it to the key of the changed issue. |  | String |
| **CamelJiraIssuePriorityId** (producer) Constant: [`ISSUE_PRIORITY_ID`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_PRIORITY_ID) | The ID of the priority of the issue, for addIssue and updateIssue. If not set, the producer looks up the ID of the priority that the CamelJiraIssuePriorityName header names. |  | Long |
| **CamelJiraIssuePriorityName** (producer) Constant: [`ISSUE_PRIORITY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_PRIORITY_NAME) | The name of the priority of the issue, for example High, for addIssue and updateIssue. Only used when the CamelJiraIssuePriorityId header is not set, and the name must match exactly. |  | String |
| **CamelJiraIssueProjectKey** (producer) Constant: [`ISSUE_PROJECT_KEY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_PROJECT_KEY) | The key of the project to create the issue in, for example CAMEL. Required for addIssue. |  | String |
| **CamelJiraIssueSummary** (producer) Constant: [`ISSUE_SUMMARY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_SUMMARY) | The summary of the issue. Required for addIssue. For updateIssue, it replaces the summary of the issue. |  | String |
| **CamelJiraIssueTransitionId** (producer) Constant: [`ISSUE_TRANSITION_ID`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_TRANSITION_ID) | The ID of the workflow transition to perform on the issue, for transitionIssue, which requires it. Jira lists the transitions of an issue at /rest/api/2/issue/{issueIdOrKey}/transitions. |  | Integer |
| **CamelJiraIssueTypeId** (producer) Constant: [`ISSUE_TYPE_ID`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_TYPE_ID) | The ID of the issue type, for addIssue and updateIssue. If not set, the producer looks up the ID of the issue type that the CamelJiraIssueTypeName header names. addIssue requires one of the two headers. |  | Long |
| **CamelJiraIssueTypeName** (producer) Constant: [`ISSUE_TYPE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_TYPE_NAME) | The name of the issue type, for example Bug, for addIssue and updateIssue. Only used when the CamelJiraIssueTypeId header is not set, and the name must match exactly. |  | String |
| **CamelJiraIssueWatchedIssues** (consumer) Constant: [`ISSUE_WATCHED_ISSUES`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_WATCHED_ISSUES) | The comma-separated list of the keys of the issues that the watchUpdates consumer watches. The consumer builds the list when it starts, and again when the number of issues that the JQL query returns changes. |  | String |
| **CamelJiraIssueWatchersAdd** (producer) Constant: [`ISSUE_WATCHERS_ADD`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_WATCHERS_ADD) | The comma-separated list of the usernames, or of the account IDs on Jira Cloud, of the users to add as watchers of the issue, for addIssue and watchers. |  | String |
| **CamelJiraIssueWatchersRemove** (producer) Constant: [`ISSUE_WATCHERS_REMOVE`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_WATCHERS_REMOVE) | The comma-separated list of the usernames of the users to remove as watchers of the issue, for watchers. |  | String |
| **CamelJiraParentIssueKey** (producer) Constant: [`PARENT_ISSUE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#PARENT_ISSUE_KEY) | The key of the first issue of the link, which the producer sends as the inward issue. Required for addIssueLink. |  | String |
| **CamelJiraChildIssueKey** (producer) Constant: [`CHILD_ISSUE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#CHILD_ISSUE_KEY) | The key of the second issue of the link, which the producer sends as the outward issue. Required for addIssueLink. |  | String |
| **CamelJiraLinkType** (producer) Constant: [`LINK_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#LINK_TYPE) | The name of the issue link type, for example Blocks or Duplicate. Required for addIssueLink. |  | String |
| **CamelJiraMinutesSpent** (producer) Constant: [`MINUTES_SPENT`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#MINUTES_SPENT) | The time spent on the issue in minutes, for the work log that addWorkLog adds, which requires it. | \-1 | int |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#FILE_NAME) | The name of the attachment, for attachFile when the body is not a java.io.File and is read as a stream. When not set, the producer uses the message ID as the name. |  | String |

## Message Body

The message body at each side of the Jira component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `null` | One message per new Issue (newIssues) or new Comment (newComments). watchUpdates sends one per watched field that changed, with its new value, such as the Status or the BasicPriority (null when cleared), or the Issue with sendOnlyUpdatedField=false.
-   With `sendOnlyUpdatedField=false`: `pojo` (`com.atlassian.jira.rest.client.api.domain.Issue`)
    
-   With `type=NEWISSUES`: `pojo` (`com.atlassian.jira.rest.client.api.domain.Issue`)
    
-   With `type=NEWCOMMENTS`: `pojo` (`com.atlassian.jira.rest.client.api.domain.Comment`)
    

Not known when `watchedFields` is set.

 |
| **Producer input** | `any` | 

Read as text: the description for addIssue and updateIssue, the comment for addComment and addWorkLog, which fail without a body, and an optional comment for transitionIssue and addIssueLink; a Map or a POJO is sent as its toString(), so marshal it first. attach uploads a file, or text, bytes or a stream named by the CamelFileName header. The other types read only headers.

-   With `type=ADDISSUE`: `null`, `text`, `bytes`, `stream` or `file`
    
-   With `type=UPDATEISSUE`: `null`, `text`, `bytes`, `stream` or `file`
    
-   With `type=TRANSITIONISSUE`: `null`, `text`, `bytes`, `stream` or `file`
    
-   With `type=ADDISSUELINK`: `null`, `text`, `bytes`, `stream` or `file`
    
-   With `type=ADDCOMMENT`: `text`, `bytes`, `stream` or `file`
    
-   With `type=ADDWORKLOG`: `text`, `bytes`, `stream` or `file`
    
-   With `type=ATTACH`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | 

The Issue created for addIssue, the Issue for fetchIssue and the List of its Comments for fetchComments. The other types leave the body unchanged.

-   With `type=ADDISSUE`: `pojo` (`com.atlassian.jira.rest.client.api.domain.Issue`)
    
-   With `type=FETCHISSUE`: `pojo` (`com.atlassian.jira.rest.client.api.domain.Issue`)
    
-   With `type=FETCHCOMMENTS`: `list` (`java.util.List<com.atlassian.jira.rest.client.api.domain.Comment>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).