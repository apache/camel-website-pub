# Jira

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create and change issues in Jira, read them, and get a message when there is a new issue, a new comment, or a change. It works with Jira Cloud and with your own Jira server.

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

Jump to: [Endpoint Options](#_generated_endpoint) (33) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (20) | [Message Body](#_generated_body)

## Example

The first route gets each new bug of the project `SHOP`. The second one creates an issue when it gets a message:

**Java**

```java
from("jira:newIssues?jql=RAW(project = SHOP AND type = Bug)&delay=60000")
    .log("New: ${body.key} ${body.summary}");

from("direct:report")
    .setHeader("CamelJiraIssueProjectKey", constant("SHOP"))
    .setHeader("CamelJiraIssueTypeName", constant("Bug"))
    .setHeader("CamelJiraIssueSummary",
        simple("Order ${header.orderId} failed"))
    .to("jira:addIssue")
    .log("Created ${body.key}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="jira:newIssues?jql=RAW(project = SHOP AND type = Bug)&amp;
               delay=60000"/>
    <log message="New: ${body.key} ${body.summary}"/>
  </route>
  <route>
    <from uri="direct:report"/>
    <setHeader name="CamelJiraIssueProjectKey">
      <constant>SHOP</constant>
    </setHeader>
    <setHeader name="CamelJiraIssueTypeName">
      <constant>Bug</constant>
    </setHeader>
    <setHeader name="CamelJiraIssueSummary">
      <simple>Order ${header.orderId} failed</simple>
    </setHeader>
    <to uri="jira:addIssue"/>
    <log message="Created ${body.key}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: jira:newIssues
      parameters:
        jql: RAW(project = SHOP AND type = Bug)
        delay: 60000
      steps:
        - log:
            message: "New: ${body.key} ${body.summary}"

- route:
    from:
      uri: direct:report
      steps:
        - setHeader:
            name: CamelJiraIssueProjectKey
            expression:
              constant:
                expression: SHOP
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

The body of the second route is the description of the issue. Afterwards, the body is the new issue.

The address and the login go into `application.properties`:

```properties
camel.component.jira.jira-url = https://example.atlassian.net
camel.component.jira.username = me@example.com
camel.component.jira.password = {{env:JIRA_API_TOKEN}}
```

> **Note**
> The Jira client of Atlassian is not in Maven Central. So Maven also downloads from `[https://packages.atlassian.com/maven-external](https://packages.atlassian.com/maven-external)`, which comes with the dependency. When your company has a Maven repository of its own, add this address to it.

## Login

 
| Your Jira | Options |
| --- | --- |
| Jira Cloud | `username` is your e-mail address, and `password` is an [API token](https://id.atlassian.com/manage-profile/security/api-tokens). Your normal password does not work |
| Your own server (Data Center) | `accessToken` is a [personal access token](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html). Do not set `username`, as the token is not used then |
| Your own server, without tokens | `username` and `password` |
| Your own server, with OAuth 1.0a | `consumerKey`, `privateKey`, `verificationCode` and `accessToken` |

Camel does what the user of the login may do, and Jira shows this user as the author. Use a user of its own for your application.

For settings of your own, such as a proxy, add a `JiraRestClientFactory` to the registry with the name `JiraRestClientFactory`.

## Get New Issues, Comments and Changes

  
| Type | You get a message for | Body |
| --- | --- | --- |
| `newIssues` | Each new issue | The `Issue` |
| `newComments` | Each new comment | The `Comment`. The header `CamelJiraIssueKey` has the key of its issue |
| `watchUpdates` | Each change of a field in `watchedFields`, which is `Status,Priority` by default | The new value, such as a `Status`. With `sendOnlyUpdatedField=false`, the whole `Issue` |

The option `jql` says which issues to look at, in the [query language of Jira](https://support.atlassian.com/jira-service-management-cloud/docs/use-advanced-search-with-jira-query-language-jql/). Write it inside of `RAW(...)`, as it has spaces and other special characters.

> **Caution**
> You only get what happens **while your application runs**. Camel does not save what it has seen. So an issue that is created during a restart is missed.

-   When there are several new issues or comments at once, the oldest one comes first.
    
-   When your route fails for an issue, it does not come again. Use a [Dead Letter Channel](eips/dead-letter-channel.md) to keep it.
    
-   Camel asks Jira every 6 seconds. Set a longer `delay`, as Jira Cloud limits the number of calls.
    

### New Issues

Camel adds the date and the order to your query. So do not write `ORDER BY`, and put an `OR` into brackets: `RAW((project = SHOP OR project = BLOG))`.

Jira Cloud needs a moment until a new issue can be found. In rare cases, an issue is missed, when it can be found only after a newer one.

### New Comments

To find new comments, Camel reads **each issue of your query, every time**. It stops after 50 issues (`maxResults`), and does not see comments on the others. So only ask for issues that were changed lately, with the newest first:

**Java**

```java
from("jira:newComments?jql=RAW(updated >= -1d ORDER BY updated DESC)"
    + "&delay=120000")
    .log("${body.author.displayName}: ${body.body}");
```

**XML**

```xml
<route>
  <from uri="jira:newComments?jql=RAW(updated >= -1d ORDER BY updated DESC)&amp;
             delay=120000"/>
  <log message="${body.author.displayName}: ${body.body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jira:newComments
      parameters:
        jql: RAW(updated >= -1d ORDER BY updated DESC)
        delay: 120000
      steps:
        - log:
            message: "${body.author.displayName}: ${body.body}"
```

### Changes

**Java**

```java
from("jira:watchUpdates?jql=RAW(project = SHOP)"
    + "&watchedFields=Status,Assignee&delay=60000")
    .log("${header.CamelJiraIssueKey}: new ${header.CamelJiraIssueChanged}");
```

**XML**

```xml
<route>
  <from uri="jira:watchUpdates?jql=RAW(project = SHOP)&amp;
             watchedFields=Status,Assignee&amp;delay=60000"/>
  <log message="${header.CamelJiraIssueKey}: new ${header.CamelJiraIssueChanged}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jira:watchUpdates
      parameters:
        jql: RAW(project = SHOP)
        watchedFields: Status,Assignee
        delay: 60000
      steps:
        - log:
            message: "${header.CamelJiraIssueKey}: new ${header.CamelJiraIssueChanged}"
```

The header `CamelJiraIssueKey` has the key of the issue, `CamelJiraIssueChanged` the name of the field, and `CamelJiraIssueWatchedIssues` the keys of all issues that Camel looks at.

-   The names of the fields are those of the Java class `Issue`, such as `Status`, `Priority`, `Assignee`, `Summary` or `Resolution`, with a capital letter.
    
-   Do not write a query such as `status = Open`. When somebody closes an issue, it is no longer in the result, and you do not get the change.
    
-   Camel looks at the first 50 issues (`maxResults`).
    

## Change and Read Issues

Each operation has the key of the issue, such as `SHOP-42`, in the header `CamelJiraIssueKey`, except `addIssue` and `addIssueLink`. All names of headers start with `CamelJira`:

  
| Type | Headers | Body |
| --- | --- | --- |
| `addIssue` | `IssueProjectKey`, `IssueTypeName` (or `IssueTypeId`) and `IssueSummary`. Also the optional ones below | The description. Afterwards, the new `Issue` |
| `updateIssue` | `IssueKey`, and what you want to change | The new description. An empty text deletes the old one. To keep it, set the body to `${null}` with Simple |
| `addComment` | `IssueKey` | The text of the comment |
| `transitionIssue` | `IssueKey` and `IssueTransitionId` | A comment, or empty |
| `attach` | `IssueKey`, and `CamelFileName` for the name of the file | The file. One in each call |
| `watchers` | `IssueKey`, and `IssueWatchersAdd` or `IssueWatchersRemove` | Not used |
| `addIssueLink` | `ParentIssueKey`, `ChildIssueKey`, and `LinkType`, such as `Blocks` | A comment, or empty |
| `addWorkLog` | `IssueKey` and `MinutesSpent` | A comment, which is required |
| `fetchIssue` | `IssueKey` | Afterwards, the `Issue` |
| `fetchComments` | `IssueKey` | Afterwards, a list of `Comment` |
| `deleteIssue` | `IssueKey` | Not used. Deletes the subtasks too |

Optional for `addIssue` and `updateIssue`:

-   `CamelJiraIssuePriorityName` or `CamelJiraIssuePriorityId`
    
-   `CamelJiraIssueComponents`, with commas between the names
    
-   `CamelJiraIssueAssigneeId` in Jira Cloud, or `CamelJiraIssueAssignee` with the name of the user on your own server
    
-   `CamelJiraIssueWatchersAdd`, only for `addIssue`
    

To keep the body for the steps after an operation, put it into a variable first. When something required is missing, you get an `IllegalArgumentException` that says what. When Jira refuses it, such as a field that your project does not have, the message fails with the answer of Jira.

### Change the Status

To change the status, you need the ID of the _transition_, which is the step from one status to the next. It is not the ID of the status. See the list for an issue in your browser, at `[https://example.atlassian.net/rest/api/2/issue/SHOP-42/transitions](https://example.atlassian.net/rest/api/2/issue/SHOP-42/transitions)`.

**Java**

```java
from("direct:close")
    .setHeader("CamelJiraIssueTransitionId", constant("31"))
    .setBody(constant("The order was sent again."))
    .to("jira:transitionIssue");
```

**XML**

```xml
<route>
  <from uri="direct:close"/>
  <setHeader name="CamelJiraIssueTransitionId">
    <constant>31</constant>
  </setHeader>
  <setBody>
    <constant>The order was sent again.</constant>
  </setBody>
  <to uri="jira:transitionIssue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:close
      steps:
        - setHeader:
            name: CamelJiraIssueTransitionId
            expression:
              constant:
                expression: "31"
        - setBody:
            expression:
              constant:
                expression: The order was sent again.
        - to:
            uri: jira:transitionIssue
```

## As JSON

The body is a Java object of the Jira client. To send it to another system, turn it into JSON with the data type `jira:application-json`:

**Java**

```java
from("jira:newIssues?jql=RAW(project = SHOP)&delay=60000")
    .transformDataType("jira:application-json")
    .to("kafka:issues");
```

**XML**

```xml
<route>
  <from uri="jira:newIssues?jql=RAW(project = SHOP)&amp;delay=60000"/>
  <transformDataType toType="jira:application-json"/>
  <to uri="kafka:issues"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jira:newIssues
      parameters:
        jql: RAW(project = SHOP)
        delay: 60000
      steps:
        - transformDataType:
            toType: jira:application-json
        - to:
            uri: kafka:issues
```

An issue then looks like this:

```json
{
  "key": "SHOP-42",
  "summary": "Order 1001 failed",
  "description": "No answer from the payment service",
  "status": "Open",
  "priority": "Major",
  "issuetype": "Bug",
  "assignee": { "displayName": "Ann", "emailAddress": "ann@example.com" },
  "reporter": { "displayName": "Bot", "emailAddress": null },
  "created": "2026-01-15T10:30:00.000Z",
  "updated": "2026-02-20T14:45:30.123Z",
  "labels": ["payment"],
  "components": ["checkout"]
}
```

And a comment:

```json
{
  "id": 10001,
  "body": "Looks good to me",
  "author": "Ann",
  "created": "2026-01-15T10:30:00.000Z",
  "updated": "2026-02-20T14:45:30.123Z"
}
```

-   A list of issues or comments becomes a JSON array.
    
-   All fields are always there. One without a value is `null`. Jira Cloud often does not tell you the e-mail address.
    
-   Your own fields of Jira are not in the JSON. Read them from the `Issue` with `${body.getFieldByName('Team').value}`.
    
-   A single value from `watchUpdates`, such as a `Status`, is not changed.
    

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
| **CamelJiraIssueKey** (common) Constant: [`ISSUE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-jira/latest/org/apache/camel/component/jira/JiraConstants.html#ISSUE_KEY) | The key of the issue, for example CAMEL-1234. Required by every producer type except addIssue and addIssueLink. The producers accept an issue key (a project key that starts with a letter and has letters, digits or underscores, a dash and a number) or a numeric issue id, and fail the exchange for any other value. The watchUpdates consumer sets it to the key of the changed issue, and the newComments consumer to the key of the issue of the comment. |  | String |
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