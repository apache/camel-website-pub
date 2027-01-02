# Camel CLI - Verify (Preview)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.25**

`camel verify` checks routes against crashes, graceful stops, restarts and failed calls, without running them. When a message can be lost or sent twice, it prints the run in which this happens, step by step.

It reads the Java and XML DSL route files that `camel validate` reads, and builds a model of each route from what Camel does for its endpoints and EIPs. Then it searches every order of events within small bounds: a few messages, at most one crash, at most one failed call.

This page shows how to use the command. See [Verify Reference](camel-jbang-verify-reference.md) for which files, code and settings it reads, and how it decides.

The command is provided by the `verify` plugin, which the Camel CLI adds the first time you run `camel verify` (the plugin is not built into the Camel CLI installer). To add it ahead of time:

```bash
camel plugin add verify
```

> **Note**
> This command is a preview. The models and the output may change from one release to the next.

## The properties

 
| Property | Holds when |
| --- | --- |
| `NoLoss` | Every message that the input reads reaches the end of a route, or a step meant to drop it, also after a crash or a stop and a restart. |
| `NoDuplicateEffect` | No remote call is made twice with the same message. |
| `NoDeadlock` | No send waits for good for a reply that cannot come. |
| `GroupCompletes` | Every aggregation group is completed, and none is dropped before it is. |

A property that a route cannot break is not printed: GroupCompletes only for a route with an aggregator, NoDeadlock only for a route with a `seda` send that waits.

## Checking routes

In this example, `camel verify` finds how a crash can lose a message:

![How a message is lost in the example. Before the crash: the file f3 with body B is read, key B is stored, and the JVM crashes before http:costly-api-call is called. After the restart: f3 is read again, key B is stored already, so f3 is skipped as a duplicate, and it is moved to .camel. http:costly-api-call never gets B, and no error is logged.](_images/camel-jbang-verify-lost-message.svg)

```bash
$ camel verify JpaIdempotentRoute.java

Route    file:target/input-files -> log -> idempotentConsumer(${body}) -> log -> http:costly-api-call
Models   file, idempotentConsumer (Camel 4.25.0); http:costly-api-call is a remote send
Assumed  jpaIdempotentRepository is persistent (class JpaMessageIdRepository, from its @Produces method; its database
         is not in the route files)
         idempotentConsumer eager=true (default), removeOnFailure=true (default)
         http:costly-api-call keeps a message once the send to it returns (the options that decide this are read for
         kafka, jms and sjms only)
Bounds   3 files (2 with the same body), at most 1 crash, at most 1 failed call

NoLoss              FAILED   counterexample below
NoDuplicateEffect   ok       no counterexample within these bounds

Guarantee: at most once. A file can be moved to .camel before http:costly-api-call gets its body.

How it happens:
  1. f1 (body A) is read. Key A is stored. http:costly-api-call is called with A. f1 is moved to .camel.
  2. f2 (body A) is read. Key A is stored already, by f1, whose call happened: f2 is skipped as a duplicate (an
     intended drop) and moved to .camel.
  3. f3 (body B) is read. Key B is stored (eager=true).
  4. The JVM crashes before the call to http:costly-api-call. f3 stays in the inbox.
  5. The application starts again. f3 is read again.
  6. Key B is stored already, by f3 before the crash, whose call never happened: f3 is skipped as a duplicate and
     moved to .camel.
  http:costly-api-call never got B, and no step meant to drop it. No error was logged.

Other settings, same bounds:
  eager=false         at least once: a crash after the call and before the key is stored calls http:costly-api-call
                      twice
  memory repository   at least once: the keys are gone after a crash, so A can be sent again
```

The report says what it read and what it assumed:

 
| Line | What it says |
| --- | --- |
| Route, Routes | The routes that are checked together: a route that reads messages from outside, and the routes it reaches through `direct` and `seda`. |
| Models | The models used, for the Camel version of the CLI. A send to a component without a model is a _remote send_: a call that can fail, and that has an effect outside Camel. |
| Assumed | What the files do not say, such as whether a repository is persistent, and the defaults of the options. Check that it is right for your application. |
| Bounds | How many messages, crashes, stops and failed calls were tried, see [Bounds](#_bounds). |
| Limits | What no model covers yet. A route with a limit is not checked, and its properties are `n/a`, see [When a route is not checked](#not-checked). |
| Other settings | The guarantee the same routes would have with another setting of an option that decides it. |
| Not checked | The routes that no route with messages from outside reaches, and the files that verify does not read. |

See [The lines of the report](camel-jbang-verify-reference.md#report) for the details.

## Which files to give

Give one or more route files, or a directory with them:

```bash
camel verify src/main/java/org/acme/routes
```

In a directory, verify reads the Java, XML and YAML files, also those in subdirectories. It leaves out the build output, `src/test`, hidden files, and the configuration of the logging frameworks.

For a Spring Boot or Quarkus project, give the directory of the route builders, not the whole source tree. Verify cannot tell what the beans and configuration classes (`@Configuration`, `@Bean`, `@ApplicationScoped`, `@Produces`, `@Component`) do to the `CamelContext`, so they are limits. Give the settings that the routes use with `--properties`:

```bash
camel verify src/main/java/org/acme/routes \
    --properties=src/main/resources/application.properties
```

See [Which files are read](camel-jbang-verify-reference.md#files) for all the cases.

## When a route is not checked

Verify gives no verdict for a route when it finds something that it does not understand, as the verdict could be wrong. This is a _limit_, and the report says which one. A limit in a step counts for the routes that have this step. A limit that may change any route, such as a configuration class, counts for every route.

These are the most common limits:

 
| Limit | What to do |
| --- | --- |
| An EIP without a model, such as `choice`, `multicast` or `wireTap`, or an `onException` | Nothing yet. The route cannot be checked. |
| A YAML file | Give the Java and XML files by name. YAML routes are not read yet. |
| A configuration class, or a class that uses the `CamelContext` | Give only the files or the directory of the route builders, when the class does not change the routes. |
| A properties file that is not read | Give it with `--properties`. |
| A placeholder that is not resolved, in a place that decides the model | Give the value with `--prop` or `--properties`. |
| A setting of Camel in the properties, such as `camel.main.` with a few exceptions | Leave it out, when it does not change what the routes do. |
| A call of a helper method in `configure()` | Nothing yet. Verify does not read what the method does to the routes. |

See [What is not checked](camel-jbang-verify-reference.md#limits) for the complete list.

## Models

 
| Step | Model |
| --- | --- |
| `file` | The file consumer: when a file is moved or deleted, and whether it is read again after a crash, from the options of the endpoint. |
| `idempotentConsumer` | The idempotent consumer with its repository and its options, such as `eager` and `removeOnFailure`. |
| `aggregate` | The aggregator with its repository, its completions and what it does on a stop (`completeAllOnStop`, `forceCompletionOnStop`). |
| `seda` | The queue, its consumer threads, the size and the wait for the reply of a send, from the options of the endpoint and the defaults of the component (`camel.component.seda.queueSize`, `defaultBlockWhenFull` and so on), and the exchange pattern of the send (`exchangePattern` on the URI, which wins over `to(ExchangePattern.InOnly, ...)`). |
| `split, filter, direct` | The split into records, a filter on a header or a predicate, and the call of a `direct` route. |
| `log, setHeader, setBody, setProperty, removeHeader, convertBodyTo, transform, marshal, unmarshal, delay, bean, process` | Local steps, which only change the message. A bean is taken as local, without a side effect, and the report says so. |

Any other EIP is a limit for now, and so are error handlers and some options of these steps. See [What is not checked](camel-jbang-verify-reference.md#limits).

## Remote sends

A remote send is done once it returns. But does the remote system then keep the message? For most components, verify cannot tell, so it takes the message as kept, and says so on the Assumed line. For `kafka`, `jms` and `sjms`, it reads the options that decide this, from the URI or from the properties (`camel.component.kafka.requestRequiredAcks`):

  
| Send | Options | Once the send returns, the message |
| --- | --- | --- |
| `kafka` | The defaults: `requestRequiredAcks=all` and `enableIdempotence=true` | is kept, and written once |
| `kafka` | `enableIdempotence=false`, with `requestRequiredAcks=all` | is kept, but can be written twice |
| `kafka` | `enableIdempotence=false`, with `requestRequiredAcks=1` | can be lost, or written twice |
| `kafka` | `enableIdempotence=false`, with `requestRequiredAcks=0` | can be lost |
| `jms, sjms` | The default, `deliveryPersistent=true`, to a queue | is kept |
| `jms, sjms` | `deliveryPersistent=false`, and the send does not wait for a reply | can be lost |

See [Remote sends in detail](camel-jbang-verify-reference.md#remote-sends) for the other cases, such as topics and transactions, and for what is taken as given about the broker.

A send that can lose the message, or write it twice, is one more branch of the search: the send returns and the route goes on, but the message is gone, or is there twice. NoLoss or NoDuplicateEffect then fails. It counts as a failed call, so `--failed-calls=0` leaves it out.

For a route that reads files and sends them with `to("kafka:orders?requestRequiredAcks=1&enableIdempotence=false")`:

```bash
$ camel verify OrdersRoute.java --messages=1 --crashes=0

Route    file:in -> kafka:orders
Models   file (Camel 4.25.0); kafka:orders is a remote send
Assumed  kafka:orders requestRequiredAcks=1, enableIdempotence=false: a record can be lost after the send returns, and
         a retry after a lost acknowledgement can write it twice
Bounds   1 file, at most 1 failed call

NoLoss              FAILED   counterexample below
NoDuplicateEffect   FAILED   counterexample below

...

How NoLoss fails:
  1. f1 (body A) is read. kafka:orders is called with A, and the send returns, but A is lost (requestRequiredAcks=1:
     the leader acknowledges the record before a follower has a copy, and fails). f1 is moved to .camel.
  kafka:orders lost A after the send to it returned, and no step meant to drop it. No error was logged.

How NoDuplicateEffect fails:
  1. f1 (body A) is read. kafka:orders is called with A, and A is written twice (enableIdempotence=false: the
     acknowledgement of the record is lost, and the producer sends it again).
  So kafka:orders has A twice.

Other settings, same bounds:
  requestRequiredAcks=all, enableIdempotence=true effectively once: no counterexample within these bounds
```

**Other settings** gives the guarantee with the setting that keeps the message and writes it once: the defaults of Kafka, or `deliveryPersistent=true` (`deliveryMode=2`) for JMS.

## Bounds

  
| Option | Default | Meaning |
| --- | --- | --- |
| `--messages` | 3 | The messages the input reads. The first two have the same body, so a duplicate is among them. |
| `--bodies` |  | The bodies of the messages, separated by commas, in place of `--messages`. For example `--bodies=1,2,STOP`. Giving both is a usage error (exit code 2), as is a bound out of range, whatever the files. |
| `--records` | 1 | The records that a split makes of each message. |
| `--crashes` | 1 | The crashes of the JVM, at most. |
| `--stops` | 0 | The graceful stops, at most. A stop can complete in time or run out of its shutdown timeout. |
| `--failed-calls` | 1 | The remote calls that fail, at most. A send that the remote system loses after it returned, or writes twice, counts as one (see [Remote sends](#_remote_sends)). With 0, such a send is still named on the Assumed line, but NoLoss and NoDuplicateEffect do not count it. |
| `--state-limit` | 100000 | The states the search visits at most. Past it, a property has no verdict. |

The bounds are small on purpose: most of the runs that break a property need only two or three messages and one fault. A property that holds within the bounds is printed as `ok`, with no counterexample within these bounds. This is not a proof for more messages or more faults.

## Property placeholders

Verify resolves placeholders such as `{{csv.location}}`, `{{key:default}}` and `{{?key}}`. A later source in this list overrides an earlier one:

1.  `application.properties` next to the first route file
    
2.  `src/main/resources/application.properties` of the project, when you give the project, its `src` or `src/main` directory, or a file below `src/main`
    
3.  the files of `--properties`, separated by commas
    
4.  `--prop`
    

```bash
camel verify RequestReplyRoute.java --prop=nested.timeout=0
```

The same properties give the options of the components that verify reads, such as `camel.component.seda.queueSize` and `camel.component.http.throwExceptionOnFailure`.

A placeholder that cannot be resolved is kept as it is. When its value decides a model, such as the `timeout` of a `seda` send, it is a limit: the route is not checked until you give the value. This is also so for functions such as `{{env:NAME}}` and `{{sys:name}}`, as verify does not read environment variables and system properties.

See [Properties files](camel-jbang-verify-reference.md#properties-files) for the encoding, and for the files that are not read.

## Choosing the properties

`--check` checks only the properties given. The guarantee and the other settings are printed only when both NoLoss and NoDuplicateEffect are checked, as the guarantee is the answer of both:

```bash
camel verify JpaIdempotentRoute.java --check=NoDuplicateEffect
```

## Exit codes and CI

 
| Code | When |
| --- | --- |
| `0` | No property checked failed. |
| `1` | A property failed, or a route file cannot be read. With `--strict` also when a property is not checked, has no verdict within the state limit, or a route is not checked. |
| `2` | An unknown option or property, or a bound out of range. |
| `66` | A file is not found, or there are no Java or XML DSL routes that read messages. |

So `camel verify --strict src/main/java` can run in CI. See [Exit Codes and Output](camel-jbang-exit-codes.md).

## JSON output

`--json` prints the report as data. For each route that reads messages from outside, it has:

-   the routes, the models, the assumptions, the limits and the bounds;
    
-   the states searched, and the time;
    
-   per property, the verdict and the steps of the run, one step per line.
    

The routes that are not checked are listed under `notChecked`. When a file given with `--properties` is not read, such as the configuration of a logging framework, a `notRead` array has one entry per file, with the reason. The text output lists these files as **Not read**.

```bash
$ camel verify JpaIdempotentRoute.java --json
{
  "reports": [
    {
      "input": "JpaIdempotentRoute.java: file:target/input-files",
      "routes": [ "file:target/input-files -> log -> idempotentConsumer(${body}) -> log -> http:costly-api-call" ],
      ...
      "properties": [
        { "property": "NoLoss", "verdict": "FAILED", "text": "counterexample below", "steps": [ "1. f1 (body A) is read. ..." ] },
        { "property": "NoDuplicateEffect", "verdict": "OK", "text": "no counterexample within these bounds" }
      ],
      "guarantee": "at most once",
      ...
    }
  ],
  "notChecked": []
}
```

## Not yet

These are not read yet:

-   YAML routes, and Camel settings in YAML
    
-   the rest DSL
    
-   route templates, and the routes made from them
    

These models follow:

-   the consumers of Kafka and JMS
    
-   transactions, and the SQL and JDBC repositories
    
-   what the return of a send means, for components other than Kafka and JMS
    
-   the choice of the Camel version of the models
    

Some code and settings are still limits although they leave the routes as they are, as verify does not read what they do. Examples are a helper method called in `configure()`, a superclass of the project (`class R extends MyBase`), and settings such as tracing or JMX. To check routes that such code does not change, give the route files only. See [What is not checked](camel-jbang-verify-reference.md#limits).