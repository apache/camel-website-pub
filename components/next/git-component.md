# Git

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Git component allows you to work with a generic Git repository.

-   **Category**: File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.16
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/git.md), [Quarkus](../../camel-quarkus/next/reference/extensions/git.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-git</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-git-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-git</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-git` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (13) | [Message Body](#_generated_body)

**URI Format**

```
git://localRepositoryPath[?options]
```

## URI Options

The producer allows doing operations on a specific repository. The consumer allows consuming commits, tags, and branches in a specific repository.

## Examples

### Producer Example

Below is an example route of a producer that adds a file test.java to a local repository, commits it with a specific message on the `main` branch and then pushes it to remote repository.

_Java-only: setting headers with GitConstants and chaining multiple git operations_

```java
from("direct:start")
    .setHeader("CamelGitFilename", constant("test.java"))
    .to("git:///tmp/testRepo?operation=add")
    .setHeader("CamelGitCommitMessage", constant("first commit"))
    .to("git:///tmp/testRepo?operation=commit")
    .to("git:///tmp/testRepo?operation=push&remotePath=https://foo.com/test/test.git&username=xxx&password=xxx")
    .to("git:///tmp/testRepo?operation=createTag&tagName=myTag")
    .to("git:///tmp/testRepo?operation=pushTag&tagName=myTag&remoteName=origin");
```

The `add` operation stages a file that is already in the working tree of the repository: the `CamelGitFilename` header is its path, relative to the root of the working tree. The operation does not write the message body. Write the file first, for example with `.setHeader("CamelFileName", constant("test.java")).to("file:/tmp/testRepo")`, and then `add` and `commit` it. As `allowEmpty` is `true` by default, a `commit` with nothing staged still creates an empty commit: set `allowEmpty=false` to have the commit fail instead.

### Consumer Example

Below is an example route of a consumer that consumes commit:

**Java**

```java
from("git:///tmp/testRepo?type=commit")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="git:///tmp/testRepo?type=commit"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: git:///tmp/testRepo
      parameters:
        type: commit
      steps:
        - to:
            uri: mock:result
```

The consumer polls the repository with the scheduler options of the endpoint, such as `delay` (500 milliseconds by default) and `initialDelay`. Each poll walks the history of the branch, or lists the tags or the branches, to find the items that it has not delivered yet, so raise `delay` for a large repository that changes seldom.

A commit, tag or branch is marked consumed only when the route processed it without a failure. When the exchange fails, the failure is reported to the exception handler of the consumer, and the item is delivered again on the next poll. It then comes after the items that followed it in the same poll, which were already delivered: the commits come from the newest to the oldest, and the tags and the branches in the order of their names.

A poll counts only the items that it marked consumed. After a poll whose items all failed, a `greedy` consumer does not poll again at once and `sendEmptyMessageWhenIdle` sends no empty message, while `backoffIdleThreshold` and `backoffMultiplier` count it as an idle poll, so they can slow down the retries of an item that keeps failing. When an item keeps failing, handle the failure in the route, for example with a dead letter channel or a handled `onException`, so that the item is marked consumed.

### Shallow Clone

Use the `depth` option to perform a shallow clone, fetching only a limited number of commits. This reduces clone time and disk usage for large repositories when full history is not needed.

**Java**

```java
from("direct:clone")
    .to("git:///tmp/myRepo?operation=clone&remotePath=https://github.com/example/repo.git&depth=1");
```

**XML**

```xml
<route>
  <from uri="direct:clone"/>
  <to uri="git:///tmp/myRepo?operation=clone&amp;remotePath=https://github.com/example/repo.git&amp;depth=1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:clone
      steps:
        - to:
            uri: git:///tmp/myRepo
            parameters:
              operation: clone
              remotePath: "https://github.com/example/repo.git"
              depth: 1
```

A `depth` of 1 fetches only the latest commit. The value must be a positive integer. When set to 0 or omitted, a full clone is performed.

### Custom config file

By default, camel-git will load `.gitconfig` file from user home folder. You can override this by providing your own `.gitconfig` file.

_Java-only: configuring custom gitConfigFile with different resource schemes_

```java
from("git:///tmp/testRepo?type=commit&gitConfigFile=file:/tmp/configfile")
    .to(....); // will load from os dirs

from("git:///tmp/testRepo?type=commit&gitConfigFile=classpath:configfile")
    .to(....); // will load from resources dir

from("git:///tmp/testRepo?type=commit&gitConfigFile=http://somedomain.xyz/gitconfigfile")
    .to(....); // will load from http. You could also use https
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Git endpoint is configured using URI syntax:

```
git:localPath
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **localPath** (common) | **Required** The path of the working tree of the local repository, the directory that holds the .git directory. The clone operation creates the repository there and fails if the directory exists, and init creates it there. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **branchName** (common) | The name of the branch. The commit consumer receives the commits reachable from it, or the commits of all refs when it is not set or not found. For the producer it is the branch to create or delete, to check out (clone and checkout, which creates it when it does not exist) or to merge into targetBranchName (merge), and add, remove, commit, commitAll, status, log, push, pull, cherryPick and clean check out this existing branch first. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **type** (consumer) | 
What the consumer receives: commit for each commit, tag for each tag, or branch for each local and remote-tracking branch. Required for the consumer. It receives all the existing items on its first poll and keeps the consumed ones in memory only, so after a restart it receives all of them again.

Enum values:

-   commit
    
-   tag
    
-   branch
    





 |  | GitType |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **allowEmpty** (producer) | Whether commit and commitAll create a commit when there is nothing to commit. If false, they fail with the EmptyCommitException of JGit instead, as git commit does without --allow-empty. The CamelGitAllowEmpty header replaces this option. | true | boolean |
| **depth** (producer) | The depth of a shallow clone in the clone operation, as the number of commits of history to fetch. For example, 1 fetches only the latest commit. The default 0 makes a full clone, and a negative value fails the clone. | 0 | int |
| **operation** (producer) | 

The operation that the producer performs. If not set, the producer takes it from the CamelGitOperation header.

Enum values:

-   add
    
-   checkout
    
-   cherryPick
    
-   clean
    
-   clone
    
-   commit
    
-   commitAll
    
-   createBranch
    
-   createTag
    
-   deleteBranch
    
-   deleteTag
    
-   gc
    
-   init
    
-   log
    
-   merge
    
-   pull
    
-   push
    
-   pushTag
    
-   remoteAdd
    
-   remoteList
    
-   remove
    
-   showBranches
    
-   showTags
    
-   status
    





 |  | String |
| **remoteName** (producer) | The name of the remote, such as origin, that pull, push and pushTag use and that remoteAdd adds. Required by these operations. |  | String |
| **remotePath** (producer) | The URL of the remote repository, such as [https://github.com/apache/camel.git](https://github.com/apache/camel.git). The clone operation clones it, and remoteAdd adds it as the remote named remoteName. |  | String |
| **tagName** (producer) | The name of the tag for createTag, which creates an annotated tag of HEAD, and for deleteTag and pushTag. For checkout, the tag that the new branchName branch starts from. |  | String |
| **targetBranchName** (producer) | The branch that the merge operation checks out and merges branchName into. If not set, merge uses init.defaultBranch of the user git config, or master when that is not set either. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **gitConfigFile** (advanced) | The git config file to read in place of the user git config (~/.gitconfig), as a URI with the classpath:, file:, http: or https: scheme. When it is set, the system git config is not read. |  | String |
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
| **password** (security) | The password, or an access token, to authenticate with the remote repository in clone, pull, push and pushTag. Used only when username is set too. |  | String |
| **username** (security) | The user name to authenticate with the remote repository in clone, pull, push and pushTag. Used only when password is set too. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.git.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Git component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGitOperation** (producer) Constant: [`GIT_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_OPERATION) | The operation that the producer performs, used only when the operation option is not set. |  | String |
| **CamelGitFilename** (producer) Constant: [`GIT_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_FILE_NAME) | The path of the file to stage (add) or to remove from the index and the working tree (remove), relative to the root of the working tree with / as separator. A directory stands for all the files below it, and file globs are not supported. Required by add and remove. |  | String |
| **CamelGitCommitMessage** (producer) Constant: [`GIT_COMMIT_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_MESSAGE) | The message of the new commit in commit and commitAll. Required by both. |  | String |
| **CamelGitCommitUsername** (producer) Constant: [`GIT_COMMIT_USERNAME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_USERNAME) | The name of the author and committer of the new commit in commit and commitAll. Used only together with CamelGitCommitEmail. Without both, JGit takes them from user.name and user.email of the git config. |  | String |
| **CamelGitCommitEmail** (producer) Constant: [`GIT_COMMIT_EMAIL`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_EMAIL) | The email of the author and committer of the new commit in commit and commitAll. Used only together with CamelGitCommitUsername. |  | String |
| **CamelGitCommitId** (common) Constant: [`GIT_COMMIT_ID`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_ID) | The commit id (the sha): of the commit consumed by the commit consumer, of the commit to cherry pick in a cherryPick operation, and of the new commit after a commit or commitAll operation. |  | String |
| **CamelGitAllowEmpty** (producer) Constant: [`GIT_ALLOW_EMPTY`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_ALLOW_EMPTY) | Whether commit and commitAll create a commit when there is nothing to commit. Replaces the allowEmpty option. |  | Boolean |
| **CamelGitAuthorName** (consumer) Constant: [`GIT_COMMIT_AUTHOR_NAME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_AUTHOR_NAME) | The name of the author of the consumed commit. |  | String |
| **CamelGitCommiterName** (consumer) Constant: [`GIT_COMMIT_COMMITTER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_COMMITTER_NAME) | The name of the committer of the consumed commit. |  | String |
| **CamelGitCommitTime** (consumer) Constant: [`GIT_COMMIT_TIME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_COMMIT_TIME) | The commit time of the consumed commit, in seconds since 1970-01-01T00:00:00Z. |  | int |
| **CamelGitBranchName** (consumer) Constant: [`GIT_BRANCH_NAME`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_BRANCH_NAME) | The full name of the consumed ref, such as refs/heads/main, refs/remotes/origin/main or refs/tags/v1. The branch and tag consumers set it and also put it in the body. |  | String |
| **CamelGitBranchLeaf** (consumer) Constant: [`GIT_BRANCH_LEAF`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_BRANCH_LEAF) | The full name of the ref that the consumed ref points to in the end, when it is a symbolic ref such as refs/remotes/origin/HEAD. For any other ref it is the same as CamelGitBranchName. |  | String |
| **CamelGitBranchObjectId** (consumer) Constant: [`GIT_BRANCH_OBJECT_ID`](https://javadoc.io/doc/org.apache.camel/camel-git/latest/org/apache/camel/component/git/GitConstants.html#GIT_BRANCH_OBJECT_ID) | The id of the object that the consumed ref points to: a commit for a branch or a lightweight tag, a tag object for an annotated tag. |  | String |

## Message Body

The message body at each side of the Git component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The full message of the commit with type=commit, the name of the ref, such as refs/heads/main or refs/tags/v1, with type=branch and tag. The commit id, author, committer and time, or the object id of the ref, are in headers. |
| **Producer input** | `any` | Not used: the operations take their input from the options and headers, such as the file in CamelGitFilename and the message in CamelGitCommitMessage. |
| **Producer output** | `unchanged`, `pojo`, `list`, `iterator` or `map` | 
The result of JGit for the operation: the Status of status, the commits of log as a RevWalk read once, a List of Refs for showBranches and showTags, the PushResults of push, the Properties of the statistics of gc. The operations that change the repository, such as add and commit, keep the body. Without the operation option the operation is taken from the CamelGitOperation header.

-   With `operation=status`: `pojo` (`org.eclipse.jgit.api.Status`)
    
-   With `operation=log`: `iterator` (`org.eclipse.jgit.revwalk.RevWalk`)
    
-   With `operation=push`: `list`
    
-   With `operation=pushTag`: `list`
    
-   With `operation=pull`: `pojo` (`org.eclipse.jgit.api.PullResult`)
    
-   With `operation=merge`: `pojo` (`org.eclipse.jgit.api.MergeResult`)
    
-   With `operation=cherryPick`: `pojo` (`org.eclipse.jgit.api.CherryPickResult`)
    
-   With `operation=showBranches`: `list`
    
-   With `operation=showTags`: `list`
    
-   With `operation=clean`: `list`
    
-   With `operation=gc`: `map` (`java.util.Properties`)
    
-   With `operation=remoteAdd`: `pojo` (`org.eclipse.jgit.transport.RemoteConfig`)
    
-   With `operation=remoteList`: `list`
    
-   With `operation=add`: `unchanged`
    
-   With `operation=checkout`: `unchanged`
    
-   With `operation=clone`: `unchanged`
    
-   With `operation=commit`: `unchanged`
    
-   With `operation=commitAll`: `unchanged`
    
-   With `operation=createBranch`: `unchanged`
    
-   With `operation=createTag`: `unchanged`
    
-   With `operation=deleteBranch`: `unchanged`
    
-   With `operation=deleteTag`: `unchanged`
    
-   With `operation=init`: `unchanged`
    
-   With `operation=remove`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).