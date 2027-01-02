# Troubleshooting

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start with one command. It asks a running application for everything that is wrong with it:

```bash
camel status shop
```

```text
shop (pid 1908952), Camel 4.25.0 (Camel): Started, up 9s
Problems:
  - route orders: 5 failed exchanges, the last: ...InvalidPayloadException: ...
Exchanges: 5 total, 5 failed,
  1 inflight (the oldest 8s, now at stock/to2 orders.camel.yaml:23)
...
Health: UP, ready, live
```

Here are two problems. The route `orders` fails on every message. And the route `stock` has had one message for 8 seconds, at line 23 of the file: it waits for an answer.

The command works for applications started with the [Camel CLI](camel-jbang.md), and for others on the same machine that have the [camel-cli-connector](../components/4.22.x/others/cli-connector.md) dependency.

-   **You have an error text**: look in [The application does not start](#_the_application_does_not_start) or [A message fails](#_a_message_fails).
    
-   **There is no error**: look in [Nothing fails, but something is wrong](#_nothing_fails_but_something_is_wrong).
    

## Read the error in the log

When a message fails, Camel logs the steps it went through:

```text
Failed delivery for (...) at orders[convertBodyTo1] orders.camel.yaml:14. ...

Message History
----------------------------------------------------------------------------
Source                 ID                      Processor
orders.camel.yaml:4    orders/orders           from[timer://orders?period=2000]
orders.camel.yaml:8    orders/setBody1         setBody[constant{12 bolts}]
orders.camel.yaml:12   orders/to1              to[log:order]
orders.camel.yaml:14   orders/convertBodyTo1   convertBodyTo[java.lang.Integer]

Stacktrace
----------------------------------------------------------------------------
...InvalidPayloadException: No body available of type: java.lang.Integer ...
Caused by: ...NumberFormatException: For input string: "12 bolts"
```

This is shortened: the table also has the time, and the type and size of the body, of each step.

Three places tell almost everything:

1.  **The first line** has the route, the step and the line in your file.
    
2.  **The last row of the table** is the step that failed.
    
3.  **The last `Caused by`** is the reason. Here, the text `12 bolts` is not a number.
    

## The application does not start

The error says where: `Failed to create route: work at: >>> to[...] <<<` marks the step.

  
| The text has | It means | What to do |
| --- | --- | --- |
| `Unknown parameters=[{showHeader=true}]` | The endpoint has no option with this name. | Look it up: `camel doc log`. Here it is `showHeaders`. |
| `No endpoint could be found for: ..., please check your classpath contains the needed Camel component jar` | The dependency of the component is missing, or its name has a typo. | Add the dependency that the message names. On Spring Boot use the starter, on Quarkus the extension. |
| `Cannot find component with name: kafak. Did you mean: kafka` | The same, in the Camel CLI. | Correct the name. |
| `Property with key [order.log] not found in properties` | A placeholder has no value. | Set it, or give a default: `{{order.log:mylog}}`. Is the right [profile](profiles.md) on? |
| `No bean could be found in the registry for: orderService` | Nothing registered a bean with this name. | See [Registry](registry.md) for how to add one. On Spring Boot, is the class in a package that is scanned? On Quarkus, can the bean be removed as unused? |
| `Unknown function: orderId` | `${orderId}` is not a function of Simple. | Say where the value is: `${header.orderId}`, `${variable.orderId}`. |
| `missing } to close the function` | The Simple expression is not complete. | Try it on its own with `camel eval`. |
| `Cannot find dataformat with name`, `No language could be found for` | A typo, or the dependency is missing. | As for a component. |
| `Unknown node id: sendTo`, `while parsing a block mapping` | The YAML has a step that does not exist, or a line with the wrong indentation. | Check the file: `camel validate yaml orders.camel.yaml`. |
| `Duplicate route ids detected: work` | Two routes have the same id. Often a file is loaded twice. | Give each route its own id. |
| `Multiple consumers for the same endpoint is not allowed: direct://a` | Two routes start with the same `direct` endpoint. | The message names both. Rename one, or use [SEDA](../components/4.22.x/seda-component.md) with `multipleConsumers=true`. |
| `Address already in use` | Another program has the port, or the application still runs. | `camel ps`, or choose another port. |
| `NoSuchMethodError`, `NoClassDefFoundError` | Two versions of a library are mixed, often of Camel itself. | `mvn dependency:tree -Dincludes=org.apache.camel`. All must have the same version: use the BOM. |

## A message fails

  
| The text has | It means | What to do |
| --- | --- | --- |
| `No consumers available on endpoint: direct://missing` | No route that runs starts with this endpoint. | The message says if a route is stopped, or if a similar name exists. See [Direct](../components/4.22.x/direct-component.md) for all causes. |
| The same, and the name looks like `direct://$%7Bheader.name%7D` | `to` does not evaluate expressions. | Use [toD](../components/4.22.x/eips/toD-eip.md). |
| `No type converter available to convert from type: ... to the required type: ...` | Camel does not know how to make one type from the other. | Often an `unmarshal` or `marshal` is missing before this step. See [Type Converter](type-converter.md). |
| `Error during type conversion from type: ...` | Camel knows how, but not with this value. | Look at the value in the last `Caused by`. |
| `HTTP operation failed invoking ... with statusCode: 404` | The server answered with an error. | Its answer is in the exception. `throwExceptionOnFailure=false` makes it a normal response. See [HTTP](../components/4.22.x/http-component.md). |
| `Connection refused` | Nothing listens on that address. | In a container, `localhost` is the container itself. |
| `The OUT message was not received within: 20000 millis` | A request over JMS or SEDA got no reply in time. | Does someone read the queue? Is a reply needed at all? If not, use `exchangePattern=InOnly`. |
| `Unexpected character`, `Unrecognized token` | The body is not JSON. | Log it before this step. It may be an error page, or empty. |

## Nothing fails, but something is wrong

  
| Symptom | Ask | Usual cause |
| --- | --- | --- |
| Nothing arrives | `camel get route`: is it started, is `TOTAL` more than 0? `camel get consumer`: does it poll? | The route is not loaded or not started. A filter such as `include` matches nothing. The consumer reads from the end of the topic. |
| The body is empty | `camel trace`: after which step? | The body is a stream that a step has read already. See [Stream caching](stream-caching.md#_why_is_my_message_empty). |
| An option has no effect | `camel get endpoint` | HTTP sends an option it does not know to the server, as part of the URL. Check the spelling. |
| It is stuck | `camel get inflight`: where, and for how long? `camel cmd thread-dump` | A call without a timeout. See [Inflight Exchanges](inflight-exchanges.md) and [Notice a silent backend](chaos-testing.md#_resilience_checklist_notice_a_silent_backend). |
| It is slow | `camel top processor`: which step takes the time? | One slow call, and one message at a time. See [Performance](performance-and-clustering.md). |
| Starting is slow | `camel get startup-recorder` | See [Startup Diagnostics](startup-diagnostics.md). |
| Messages come twice, or are lost | The log of the broker, and restarts of the application | When the source forgets the message. See the page of the component, such as [Kafka commits](../components/next/others/kafka-commits.md) and [Delivery Guarantees](delivery-guarantees.md). |
| Memory grows | `camel get inflight`, and a heap dump | Large messages in memory, or groups of an [Aggregate](../components/4.22.x/eips/aggregate-eip.md) that never complete. See [Large payloads](large-payloads.md). |
| Health says DOWN | `camel get health` | One consumer that is down makes the whole application not ready. See [Health Checks](health-check.md). |
| It does not stop | The log: `Waiting as there are still 1 inflight and pending exchanges to complete` | A message is in progress. See [Graceful Shutdown](graceful-shutdown.md). |

## Look closer

 
| To see | Use |
| --- | --- |
| the errors, with the message that caused them | `camel get error` |
| each step of each message, with body and headers | `camel trace`, or the [Tracer](tracer.md) |
| one message, step by step | `camel debug` |
| the errors on the route diagram | the [Errors tab](camel-jbang-tui-errors.md#_troubleshooting_errors) of the Camel TUI |
| more of what one component does | `logging.level.org.apache.camel.component.http = DEBUG` |
| an explanation in plain words | `camel ask "why do orders fail?"`, with an [AI provider](camel-jbang-ai-providers.md) |

## Ask for help

A good question gets a quick answer. Send:

-   the version of Camel, Java, and Spring Boot or Quarkus
    
-   the smallest route that shows the problem, best with `timer`, `log` and `direct` only
    
-   the whole error, from `Failed delivery` or `Failed to create route` to the last `Caused by`. Remove passwords and data of customers.
    

The [support page](/community/support/) says where to ask.