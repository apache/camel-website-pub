# Error Registry

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The error registry keeps the last errors of the routes in memory, each with the message that caused it: where it failed, the exception, the body and headers, and the steps before. So you can look at an error after it happened, also when the log does not say enough.

## See the errors

With `camel run`, the registry is on. This is what it shows after an order had the text `ten` instead of a number:

```bash
camel get error orders
```

```text
 AGO  ROUTE    NODE            HANDLED  COUNT  EXCEPTION                MESSAGE
  7s  invoice  convertBodyTo1   false       3  InvalidPayloadException  No body available of type: java.lang.Integer...
  8s  invoice  convertBodyTo1   false       2  InvalidPayloadException  No body available of type: java.lang.Integer...
```

To see all about the newest one, with the message, the steps and the stack trace:

```bash
camel get error orders --last
```

Other options filter the list, such as `--route=invoice`, `--exception=Timeout`, `--ago=5m` and `--handled=false`. The Errors tab of the [Camel TUI](camel-jbang-tui-errors.md) shows the same, and the error on the diagram of the route.

## Turn it on

With the `dev` [profile](profiles.md), such as with `camel run`, it is on. Otherwise it is off. To turn it on:

**Application Properties**

```properties
camel.errorRegistry.enabled = true
```

**Java**

```java
context.getErrorRegistry().setEnabled(true);
```

> **Caution**
> The registry has the body and the headers of the messages, which can be personal data or passwords. To keep the errors without the body, set `camel.errorRegistry.bodyMaxChars = -1`.

## How many are kept

The registry keeps the last 100 errors, and **at most 3 of the same kind**: the same route, step and exception. So when one server is down for an hour, its errors do not push out all others. `COUNT` says how many there were of this kind, also when the older ones are gone.

Nothing is written to disk. The errors are gone after a restart.

## Options

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.errorRegistry.enabled` | `false` | Keep the errors. |
| `camel.errorRegistry.maximumEntries` | `100` | How many errors to keep in total. |
| `camel.errorRegistry.maximumEntriesPerKind` | `3` | How many errors to keep of the same route, step and exception. |
| `camel.errorRegistry.timeToLiveSeconds` | `0` | Remove an error after this time. `0` is never. |
| `camel.errorRegistry.bodyMaxChars` | `32768` | Clip a longer body. `0` is no limit, and `-1` leaves the body out. |
| `camel.errorRegistry.bodyIncludeStreams` | `false` | Include bodies that are streams also when [stream caching](stream-caching.md) is off. |
| `camel.errorRegistry.bodyIncludeFiles` | `true` | Include the content of files, which must be read for it. |
| `camel.errorRegistry.includeExchangeProperties` | `true` | Include the exchange properties. |
| `camel.errorRegistry.includeExchangeVariables` | `true` | Include the variables. |
| `camel.errorRegistry.includeRouteStopping` | `false` | Also keep a message that was stopped because its route or the application stopped (`RouteStoppingException`). Nothing failed in the route, but some consumers lose such a message, so this shows how often it happens. |

## What is kept of an error

 
| What | Description |
| --- | --- |
| Exchange id | The id of the message |
| Route and step | Where it failed. The `From Route` is the route where the message started, which can be another one. |
| Location | The source file and line, when `camel.main.sourceLocationEnabled` is on |
| Endpoint | Where the message was sent to when it failed. It is empty when the failing step did not send it. |
| Exception | With the stack trace |
| Handled | `true` when a clause such as [`onException`](exception-clause.md) with `handled(true)`, or a dead letter queue, took the message |
| Message | The body, headers, properties and variables, as they were when it failed. This is a copy: the registry does not hold on to the exchange. |
| History | The steps before, when `camel.main.messageHistory` is on |
| Thread and time | When it failed, and in which thread |

`sourceLocationEnabled` and `messageHistory` are on with the `dev` profile. Without the history, the step is not known either.

## In Java

```java
ErrorRegistryView errors = context.getErrorRegistry()
    .forRoute("invoice");

for (BacklogErrorEventMessage error : errors.browse()) {
    LOG.info("{} at {}: {}", error.getRouteId(), error.getToNode(),
        error.getException().getMessage());
}
```

`browse(10)` returns the last 10, and `clear()` removes them. Without `forRoute`, these are the errors of all routes.

## With HTTP or JMX

The [developer console](camel-console.md) `errors` has these options:

 
| Option | Shows only |
| --- | --- |
| `routeId` | the errors of this route |
| `limit` | so many errors |
| `exception` | the errors with this text in the class name of the exception |
| `ago` | the errors in this time before now, such as `60s`, `5m` or `1h` |
| `handled` | the errors that were handled (`true`), or not (`false`) |

With `stackTrace=true`, it shows the stack traces too.

In JMX, the MBean `type=services,name=DefaultErrorRegistry` has operations to see and remove the errors, and attributes to turn it on and to change the options.