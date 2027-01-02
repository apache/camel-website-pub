# Chaos - Rules

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Chaos](chaos.md)

This page has all parts of a rule of [camel-chaos](chaos.md). Read that page first: it shows how to add a rule and read the report.

## The form of a rule

A rule is one line. First comes the target, then the fault with its parameters as `name=value`, then `at`, `in`, `when`, `rate`, `from` and `until`, and at the end an optional expectation.

```none
target:  route=<id> | endpoint=<uri> | component=<name> | step=<id>    (* matches any characters)
         | service=<name>    (a service of camel infra, for stall and lifecycle)
fault:   error | delay | drop | corrupt | duplicate | stall | lifecycle, with its parameters
at:      send | reply | dlq | poll | entry | step    (optional)
in:      in=<route id> narrows the sends, polls and steps of endpoint=, component= and step= to a route
         (* matches any characters; optional)
when:    a condition on the message in the simple language, in quotes (when="${header.country} == 'ES'");
         the rule fires only for the messages that meet it (optional)
rate:    a probability (rate=0.3), every Nth match (rate=every:5), or bursts (rate=burst:5s/30s: every match
         during the first 5s of each 30s); without it every match fires
from:    when the rule starts after it is added (from=+30s), such as after the warm-up; without it at once
until:   a number of matches (until=100) or a time (until=2m), counted from the start; without it
         camel.chaos.maxDuration
time:    a number with a unit (ms, s, m, h, d), also combined as 1m30s; a number alone is milliseconds
expect:  expect=<route id>:<count> (at least that many completed exchanges), or
         expect=<route id>:<kind><op><count> with kind completed | handled | failed | redeliveries
         and op >= | <= | = (such as expect=orders:handled<=0), or a time
         expect=<route id>:meanTime|maxTime<op><time> (such as expect=orders:meanTime<=2s), or the
         messages lost between two routes expect=<route id>-><route id>:lost<op><count> (such as
         expect=orders->shipping:lost<=0); with an optional within=<time>
draw:    draw=<rule id> draws the random choices as the rule with that id did (draw=r2), see Time and the seed
```

Quote a value with spaces or a `;` with `"` or `'`. Inside quotes, write `\"`, `\'` and `\\` for a quote and a backslash.

[Rules](chaos.md#_rules) on the main page has a short table of these parts with examples.

### Patterns

`*` stands for any characters, and can be anywhere in the pattern. Upper and lower case are different. Patterns are not regular expressions.

 
| Target | What the pattern is compared with |
| --- | --- |
| `endpoint=` | The endpoint URI, with or without its query parameters. The `//` after the scheme does not count, so `kafka:orders*` matches `kafka://orders?brokers=b1`. |
| `component=` | The scheme of the URI only. A pattern with a `:` (`component=http:localhost`) is rejected. The error shows the `endpoint=` pattern to use instead. |
| `route=` | The route id. For `stall` and `lifecycle` it is one id, not a pattern. |
| `step=` | The id of the step, such as `to1`, or the id that you set with `id("enrich")`. |
| `service=` | The name of one service of `camel infra`, not a pattern. |
> **Note**
> The patterns of `interceptSendToEndpoint` work in another way. They ignore case, and can be regular expressions.

Some HTTP endpoints have a URI that starts with their address. Chaos puts the default name of the component in front, so you always write the component name first:

  
| Endpoint | Its endpoint URI | Write in the rule |
| --- | --- | --- |
| `undertow:http://inventory/stock` | `http://inventory/stock` | `endpoint=undertow:http://inventory/stock` or `component=undertow` (not `component=http`) |
| `netty-http`, also when the component was added under another name | `netty-http://http://inventory/stock` | `endpoint=netty-http:http://inventory/stock` or `component=netty-http` |

### Ids and versions

A rule gets an id when it is added (`r1`, `r2`, …​), and has version 1. When you change it, a new rule with the same id and the next version replaces it. The replaced rule stays in the report. So the report can have several entries for one id, and the one with the highest `version` is the latest.

### How often: rate

 
| Rate | The rule fires |
| --- | --- |
| none | At every match. |
| `rate=0.3` | At 30% of the matches, by random choice. |
| `rate=every:5` | At every fifth match. |
| `rate=burst:5s/30s` | At every match during the first 5 seconds of each 30 seconds, and at none in between. Use it for short outages. The time counts from the start of the rule. |

A burst must be shorter than its period, and the period can be at most `camel.chaos.maxDuration`.

### When: from and until

-   **`from=+30s`** starts the rule 30 seconds after it is added, such as after the warm-up of the application. A rule of `camel.chaos.rules` starts 30 seconds after the context has started. Until then the rule is `waiting`, and does not count matches. `from` can be at most `camel.chaos.maxDuration`.
    
-   **`until=2m`** ends the rule after 2 minutes, counted from its start. So `from=+30s until=1m` fires from 30 seconds to 1 minute 30 seconds after the rule is added.
    
-   **`until=100`** ends the rule after 100 matches, not after 100 faults. So a rule with `rate=every:N` and an `until` count below N can never fire, and is rejected.
    
-   **Without `until`** the rule ends after `camel.chaos.maxDuration`. This is also the limit for a rule with a number of matches.
    

A `stall` or `lifecycle` rule ends when its route is back, see [Route lifecycle faults](#_route_lifecycle_faults).

### The sends and steps of a route

`in=` narrows a rule to the sends, steps and polls of some routes. Use it when you know the route, but not the endpoint URI or the step id. Step ids are often generated, such as `to3`.

```none
endpoint=http:* in=orders error status=503      # the HTTP calls of route orders
step=* in=orders delay duration=500ms           # every step of route orders
component=kafka in=order* drop                  # the Kafka sends of the routes whose id starts with order
endpoint=* in=orders error at=send rate=0.1     # 10% of all the sends of route orders
```

-   The route is the one that the exchange is in. When `orders` calls another route with `direct:`, the sends in that route are not in `orders`. Use a pattern to have more routes (`in=order*`).
    
-   With `at=poll` it is the route whose consumer polls.
    
-   `in=` is checked before the rate. So `rate` and the count of `until` see only the matches in those routes.
    
-   `route=`, `stall` and `lifecycle` take no `in=`, as they have a route already.
    
-   There is a warning when no route matches `in=`, or when the rule matches nothing inside those routes. The warning says what is there.
    

### A condition on the message

`when=` fires a rule only for some messages. Write the condition in the [Simple](../languages/simple-language.md) language, in quotes:

```none
endpoint=http:stock* error status=503 when="${header.country} == 'ES'"
route=orders error rate=0.1 when="${header.priority} == 'high'"
endpoint=kafka:orders* duplicate when="${body} contains 'refund'"
```

-   The condition is checked before the rate. So `rate` and the count of `until` see only the messages that meet it.
    
-   A condition that is not valid Simple is refused when you add the rule. Only Simple is supported. A language in front, such as `groovy:`, is refused, too.
    
-   A condition that throws an exception, such as a method call on a missing header, is not met. The exchange goes on, and the report counts it in `skippedReasons`.
    
-   A poll has no message. So a rule with `when=` leaves out the polls, and `at=poll`, `stall` and `lifecycle` take no `when=`.
    
-   For "5% of all orders, and all orders from Spain", add two rules: one with `rate=0.05` and one with `when=`.
    

On the command line, put the rule in `'` and a text inside the condition in `\"`: `--rule='endpoint=http:stock* error when="${header.country} == \"ES\""'`.

#### Conditions on the body

A condition can read the body, with `${body}`, `${bodyAs(...)}`, `jsonpath`, `jq` or `xpath`. A stream body is read from the stream cache, so the route still reads the whole body after it. This also works for a reply that is a stream (`at=reply`). When stream caching is off, such a condition is refused, as it would use up the stream.

## Targets and hooks

A _hook_ is a point where a rule can act, such as the send to an endpoint. Each target has some hooks, and each hook offers some of the faults:

   
| Target | Hook (`at=`) | What it is | Faults |
| --- | --- | --- | --- |
| `endpoint=`, `component=` | `send` | A send to the endpoint | `error`, `delay`, `drop`, `corrupt`, `duplicate` |
| `poll` | A poll of the consumer | `error`, `delay`, `drop` |
| `reply` | The reply of a send that succeeded. Only with `at=reply` | `error`, `corrupt` |
| `dlq` | The send of the dead letter channel. Only with `at=dlq` | `error`, `delay`, `drop`, `corrupt` |
| `route=` | `entry` | A message enters the route | `error`, `delay`, `corrupt` |
| (no `at`) | The route itself | `stall`, `lifecycle` |
| `step=` | `step` | A step runs | `error`, `delay` |
| `service=` | (no `at`) | The container of a service that `camel infra run` runs on this machine | `stall`, `lifecycle` |

-   Without `at=`, a rule fires at every hook of its target that offers the fault, except `reply` and `dlq`. So `endpoint=file:inbox* drop` skips the polls of `file:inbox`, and also drops the sends to it.
    
-   With `at=`, it fires at that hook only, such as `at=poll`.
    
-   A rule with a hook or a fault that the target does not have is rejected. The error names the hooks of the target.
    
-   When several rules match, they are asked in the order they were added. The first one that fires decides the fault.
    
-   `route=orders error rate=0.05` fails 5% of the exchanges that enter the route. To fault its sends and steps, use `endpoint=`, `component=` or `step=` with `in=orders`.
    

### The hooks in the list and the report

The list and the report show the `hooks` where a rule can fire now:

-   `poll`, only when a route reads the endpoint with a scheduled poll, such as `file` or `ftp`. Kafka and JMS do not poll on a schedule.
    
-   `send` and `reply`, only when something sends to the endpoint: a `to`, or an endpoint that a template sent to. A `toD`, `wireTap`, `enrich`, `recipientList`, `routingSlip` or `dynamicRouter` counts when its URI may match.
    
-   any hook where the rule has fired already.
    

This is only what is shown. The rule still fires at all its hooks. So a later send, such as from a `ProducerTemplate`, is faulted too.

## Faults

  
| Fault | Parameters | Effect |
| --- | --- | --- |
| [`error`](#_error) | `exception=<class>`, `message=<text>`, `after=<time>`. For HTTP components also `status=<code>`, `header.<name>=<value>` and `body=<text>` | The send, step or poll fails. |
| [`delay`](#_delay) | `duration=<time>`, such as `500ms`, or a range such as `100ms..2s` | It waits first, as for a slow endpoint. |
| [`drop`](#_drop) | none | The message is not sent, or the poll is skipped. |
| [`duplicate`](#_duplicate) | none | The message is sent twice. |
| [`corrupt`](#_corrupt) | `mode=headers|charset|truncate|empty|remove-header`, and `header=<name>` for `remove-header` | The message is changed. |
| [`lifecycle`](#_route_lifecycle_faults) | `action=suspend|stop|remove`, `duration=<time>`, `repeat=<n>` with `every=<time>` | The route is down for a while. |
| [`stall`](#_route_lifecycle_faults) | `duration=<time>`, `repeat=<n>` with `every=<time>` | Short for `lifecycle action=suspend`. |

### error

The send, step or poll fails with an exception:

 
| You write | What happens |
| --- | --- |
| nothing more | It fails with a `ChaosException`, which is a `RuntimeCamelException`. |
| `exception=java.net.ConnectException` | It fails with that exception. |
| `message="broker down"` | The exception has this message. |
| `after=5s` | It waits 5 seconds and then fails, as a call that times out. The producer is not called. Name the exception that the client throws, such as `exception=java.net.SocketTimeoutException`. Not for `at=reply`. |
| `status=503` | It fails as an HTTP call does with that status, see the next section. |

The class of `exception=` must be on the classpath of the application. A rule is rejected when:

-   the class is not found, is abstract or not public, or is not a `Throwable`
    
-   it has no public constructor that takes a `String`, and no public constructor without arguments
    
-   there is a `message`, but no constructor that takes a `String`
    
-   it is an `InterruptedException` or a subclass. Camel stops routing an exchange that failed with one, without error handling.
    

> **Important**
> The constructor of the class runs when the fault fires. So treat a rule as code of a trusted developer, like a route. Rules come only from `camel.chaos.rules` and scenarios (marked `insecure:dev`), from Java, and from the CLI connector, which the Camel CLI, `camel ask` and the MCP tools use. They never come over the HTTP server of the application.

### error with an HTTP status

`status=<code>` (300 to 599) fails the send as the HTTP component does for that status. It has the standard reason phrase, such as `Service Unavailable` for 503. Add response headers with `header.<name>=<value>`, and a response body with `body=<text>`:

```none
endpoint=https:inventory* error status=503 header.Retry-After=5 body="try later"
```

 
| Component | Exception |
| --- | --- |
| `http`, `https`, `undertow`, `vertx-http` | `HttpOperationFailedException` of camel-http-base |
| `netty-http` | `NettyHttpOperationFailedException` of camel-netty-http, with a Netty `FullHttpResponse` |

-   A `status` rule acts only at sends and replies. At an endpoint of another component it does nothing, and the report counts it as skipped.
    
-   A `rest:` endpoint is such another component, as it calls the HTTP component without a send.
    

#### The message after an HTTP status

When the endpoint has `throwExceptionOnFailure=false`, or an `okStatusCodeRange` with the status, there is no exception. The send returns a response, with the `header.*` values as headers and the `body` (empty without it).

Chaos sets the same message headers as the component, so your error handler sees what it sees after a real failure:

  
| Component | When it fails | When it returns the response |
| --- | --- | --- |
| `http`, `https` | `CamelHttpResponseCode` and `CamelHttpResponseText` | The same, with the headers and the body of the rule |
| `undertow` | `CamelHttpResponseCode`, and the headers and body of the rule. No reason phrase | The same as when it fails |
| `netty-http` | `CamelHttpResponseCode` and `CamelHttpResponseText`, and the headers and body of the rule | The same as when it fails |
| `vertx-http` | The message does not change | `CamelHttpResponseCode` and `CamelHttpResponseText`, with the headers and the body of the rule |

-   `CamelHttpResponseText` is set only when the status has a standard reason phrase.
    
-   For `undertow` and `netty-http`, the message keeps the request headers. After a real call with `undertow` it has only the response headers.
    

### delay

The thread that sends, runs the step or polls waits first. With a range such as `duration=100ms..2s`, each delay is a random time between the two. The same seed gives the same delays.

### drop

A send reports success, but the producer is not called. A poll is skipped.

### duplicate

The message is sent twice, as when a sender or a broker delivers it again. This tests that the receiver copes with it, such as a route with an `idempotentConsumer`:

```none
endpoint=kafka:orders* duplicate rate=0.05
```

-   The second send has a copy of the same message. A stream body is cached first, so both sends have all of it.
    
-   When the first send fails, there is no second one.
    
-   With a reply (InOut), the route goes on with the reply of the second send.
    
-   The report counts one fault, and the sending and sent events fire once.
    
-   It works only for sends (`at=send`).
    

To check what the receiver did, use the expectation [Duplicates](#_duplicates).

### corrupt

The message is changed before it is sent, when it enters the route, or as a reply:

 
| Mode | What changes |
| --- | --- |
| `headers` | Every header gets a random value, except the ones of Camel itself (`Camel*`). |
| `charset` | A text body becomes UTF-16 bytes, while the exchange keeps its charset. So the text is read wrongly. This works for a `String`, a body that converts to text, and a local file, which is read into memory. It does not work for a stream, a reader or a remote file such as FTP. |
| `truncate` | The body ends after its first half. This works for a `String`, a `byte[]`, an `InputStream` and a stream cache. A stream is read into memory. |
| `empty` | The body becomes an empty `String`, no bytes, or an empty stream or reader. Any other body, such as a POJO or a file, becomes null. |
| `remove-header` | The headers that `header=` names are removed. It is a name or a pattern (`header=X-Trace-*`), and ignores case. Without `header=`, all headers are removed except the ones of Camel itself. |

When a mode cannot change the message, the message stays as it is. The report counts the rule as skipped, with the reason.

#### What the route goes on with

At a send, the exchange that is sent is changed. What the route then has depends on the EIP:

 
| EIP | The route goes on with |
| --- | --- |
| `to` | The changed message, unless the endpoint replies with a new one |
| `wireTap` | Its own message, as a copy is sent |
| `enrich`, `multicast`, `recipientList` | What the aggregation strategy keeps. By default this is the reply of the enrich, or of the last send |

## Where the faults are raised

Most of the time a fault looks like a real failure at that place, so the error handler of the route handles it. This section has the details per hook.

> **Note**
> The steps and sends inside `onException` and `doCatch` are also steps and sends of the route. So `step=*` and `endpoint=*` fail those, too. Name the endpoints or steps that you test, to keep them out.

Other tools can use the same send and step hooks of Camel. Chaos runs after them, next to the producer or the step. So a tool that observes sends or steps sees a fault of chaos as a failure of the producer or the step.

### send

Every send that fires `ExchangeSendingEvent`: `to`, `toD`, `wireTap`, `enrich`, `recipientList`, `routingSlip`, `dynamicRouter`, and a `ProducerTemplate`.

-   An `error` is a real failure for `onException`, redelivery and the dead letter channel. Each redelivery asks the rules again.
    
-   A `ProducerTemplate` has no error handler, so its caller gets the exception.
    
-   The send of the dead letter channel is not a `send`. It has its own hook, `dlq`.
    

### reply

After a send that succeeded, only with `at=reply`. So the work was done: the payment was made, or the message was published.

-   `error` then fails the send, as when the reply is lost. A redelivery sends again. This tests that the other side copes with a duplicate. `status=` gives the failure or the response of the HTTP component, as at `send`.
    
-   `corrupt` changes the reply, which the route goes on with.
    
-   `delay` and `after=` are not possible here, as the reply can run on an I/O thread, which must not wait.
    

There is no reply when the send failed, or when chaos failed or dropped it. The send of the dead letter channel has none either.

### dlq

The send of `deadLetterChannel(...)` to its endpoint, only with `at=dlq`. So a rule such as `endpoint=*` does not lose the messages that the dead letter channel keeps.

-   When a rule fails or drops this send, the message does not reach the dead letter channel. By default (`deadLetterHandleNewException`) the exchange still counts as handled. So the message is gone, and the report counts it as lost.
    
-   With `delay` or `corrupt` the message is delivered, late or changed.
    

### poll

The polls of routes with a scheduled poll consumer, such as `file`, also with a `pollStrategy` of your own.

-   `drop` skips the poll. The poll strategy is not asked.
    
-   `error` fails the poll after the strategy began it. So the rollback of the strategy and the exception handler of the consumer see it as a real failure. An exception that is not a `RuntimeException` is wrapped in a `RuntimeCamelException`.
    
-   After a `delay`, the poll is skipped when the consumer was stopped or suspended meanwhile.
    

Chaos does not act on the polls of `pollEnrich` and `ConsumerTemplate`.

### entry

Each exchange that enters the route, once. An exchange that enters again, in a loop or by a redelivery, is not asked again. Use it for "fail 5% of route orders". With `step=* rate=0.05` every step fails 5%, which adds up to more.

-   `corrupt` changes the message before the first step.
    
-   `error` and `delay` act at the first step. So `onException`, redelivery and the dead letter channel of the route apply. A redelivery of that step runs the step itself.
    
-   When the route does not handle the error, the consumer gets the failed exchange, as for any failure: a JMS message is rolled back, a file stays where it was, and an HTTP client gets a 500.
    
-   A `delay` makes most consumers wait, so they take fewer messages.
    

There is no `drop` here, as the consumer would then commit a message that the route never processed. To fault the consumer itself, use `at=poll`, `stall` or `lifecycle`.

### step

Each step of a route, right before it runs, once for each attempt.

-   An `error` is handled as a failure of the step: by `onException`, redelivery, the dead letter channel, or by `doCatch` inside `doTry`. With `noErrorHandler()` nothing handles it. See `StepHook` for the steps that have no error handler of their own, such as inside `doTry` or with camel-jta.
    
-   An `error` also skips the `intercept()` processors of the step, and a `delay` waits before them.
    
-   A disabled step is not asked.
    

## Route lifecycle faults

`stall` and `lifecycle` act on a route, not on its messages. They take the route down, and bring it back:

 
| Rule | What happens |
| --- | --- |
| `route=poller stall duration=20s` | Route `poller` is suspended, and resumed 20 seconds later |
| `route=orders lifecycle action=stop duration=1m` | Route `orders` is stopped, and started after a minute |
| `route=orders lifecycle action=remove duration=10s` | Route `orders` is removed, and the same route is added back after 10 seconds |
| `route=poller stall duration=20s from=+1m` | The same as the first, but it begins after a minute |

-   The rule acts when it is added, or after `from=`. A rule of `camel.chaos.rules` acts when the context has started.
    
-   `at`, `rate` and `until` are rejected. You can add an expectation (`expect=`, `within=`).
    
-   `route=` is the id of one route, not a pattern. A rule for a route that does not exist is rejected. With `camel.chaos.rules` the application then does not start.
    
-   `duration` can be at most `camel.chaos.maxDuration`.
    
-   When the consumer of the route does not support suspend, the route is stopped and started instead.
    

### A route that goes down more than once

`route=orders stall duration=10s repeat=3 every=1m` suspends route `orders` three times for 10 seconds. Each time begins a minute after the last one began.

-   `every` must be longer than `duration`, so the route is back before it goes down again.
    
-   All rounds must be done within `camel.chaos.maxDuration`: `(repeat - 1) * every + duration`.
    
-   `repeat` can be at most 100.
    
-   When someone else stopped the route meanwhile, it is left as it is, and the rule ends (`skipped`).
    
-   When you remove the rule between two rounds, it ends, and the route stays up (`back`).
    

### What can change the plan

Chaos only brings back what it took down:

  
| What happened | What chaos does | State |
| --- | --- | --- |
| The route is not started when the rule acts | Nothing. The report has the reason | `skipped` |
| Someone else changed the route while it was down: stopped, started or removed it, or loaded a new one with the same id (such as a reload in dev mode) | It leaves the route as it is. The report has the reason | `left` |
| You remove, change or clear the rule while the route is down | It brings the route back at once | `back` |
| The context stops while the route is down | It does not bring the route back | `cancelled` |
| The action or the comeback fails, such as a route that cannot start | It logs and reports the failure | `failed` |

-   When the context is started again after it stopped, a route that was removed stays removed. A suspended or stopped route is as the start of the context leaves it.
    
-   When the action fails halfway and leaves the route stopped or suspended, chaos still brings it back after the duration. The state is then `down` and `back`, and the reason says what failed.
    
-   Adding the rule returns at once, also when the route waits for its exchanges to finish.
    
-   The actions of all rules run one after another. So a comeback can be late when another rule stops a route and waits for its exchanges.
    
-   When you replace a rule whose route is down, the new rule acts after the route is back.
    

### action=remove

This works for routes in Java, XML and YAML DSL, as chaos needs the route definition to add the route back. The route comes back with the route configurations it had.

It is rejected for a route created from a route template or a kamelet. Use `stop` or `stall` for these. While a rule has a route removed, you can still add or change a rule for that route.

### With the supervising route controller

With `camel.main.routeControllerSuperviseEnabled=true`, the controller does not restart the route while chaos has it down. After the comeback the controller supervises the route again, also after `action=remove`. When the start fails, the controller tries again.

The controller starts the routes in the background. So a rule of `camel.chaos.rules` can find its route not started yet, and then does nothing. Add such a rule when the route runs.

### Lifecycle rules in the report

The report shows what the rule did, with the times after the rule was added:

```text
    r3 ended: route=poller stall duration=20s
      matches 1, fired 1, skipped 0
      suspended route poller at +4ms, resumed at +20s6ms (down 20s2ms)
```

With `repeat=` the line has the round, and between two rounds when the next one starts (`round 1 of 3: suspended route orders at +2ms, resumed at +10s5ms (down 10s3ms); round 2 in 49s`).

In JSON each action counts in `fired.lifecycle`, and the rule has a `lifecycle` object. `camel get chaos --json` and the `chaos` developer console have it, too:

 
| Field | Meaning |
| --- | --- |
| `action`, `route`, `duration` | As in the rule. For a service rule, `service` instead of `route` |
| `state` | `pending` (also between two rounds), `acting`, `down`, `comingBack`, `back`, `skipped`, `left`, `failed` or `cancelled` |
| `round`, `repeat`, `every` | How many times it took the route down, and the values of the rule (with `repeat=`) |
| `actsIn` | Milliseconds until it acts, or acts again |
| `downAt`, `backAt` | When the last round took the route down and brought it back, in milliseconds after the rule was added |
| `backIn` | Milliseconds until the route comes back, while it is down |
| `endedEarly` | Present when the rule was removed while the route was down |
| `reason` | Why it did not go as planned |

## Faults on a camel infra service

A rule can also take a broker or a database down for real. This shows if the consumers and producers of your routes get their connections back. The service must run with `camel infra run`, see [Dev services](../../../manual/camel-jbang-dev-services.md).

  
| Rule | Docker commands | What the clients see |
| --- | --- | --- |
| `service=kafka stall duration=10s` | `docker pause`, `docker unpause` | The service is there, but does not answer. The clients wait until their timeouts. |
| `service=kafka lifecycle action=stop duration=30s` | `docker stop`, `docker start` | The connections are refused, and the clients must reconnect. The container keeps its data and its ports. |

For example, with an integration that reads from Kafka:

```bash
camel infra run kafka
camel run orders.yaml --chaos
camel cmd chaos-add --rule='service=kafka lifecycle action=stop duration=20s expect=orders:failed<=0 within=1m'
```

Do not stub Kafka in this case (`camel run --stub`), so the routes use the broker of `camel infra`.

-   A service rule works as a route rule: with `from=`, `repeat=`, `every=` and an expectation. It has the same states, and is in the same report.
    
-   `action=remove` is rejected, as it would lose the data of the container. `camel infra restart` makes a new container.
    
-   The service is the name that you give to `camel infra run` (`kafka`, `postgres`, …​), not a pattern.
    
-   The integration must run on the same machine and as the same user as `camel infra`. Chaos finds the container in the file `infra-<service>-<pid>.json` in the `.camel` folder of the home directory, and calls the `docker` command. Podman works through its `docker` command.
    
-   A rule is rejected when `camel infra` does not run the service, or runs it without a container (an embedded service).
    

### How the service comes back

-   A container that is not running when the rule acts is left alone (`skipped`). One that someone changed meanwhile is left as it is (`left`).
    
-   When you remove the rule while the service is down, the service comes back at once.
    
-   When the application stops while the service is down, chaos brings the service back first. This is different from a route, as the service is not part of the application.
    
-   After `kill -9` of the application, chaos cannot do this. Find the container with `docker ps -a`, and use `docker unpause` or `docker start`. Or use `camel infra restart` for the service.
    

### Suggestions for a service

`camel cmd chaos-suggest`, the Camel TUI and the AI tools suggest both faults for each service of `camel infra` that the routes use. Their names are `service-down` and `service-hang`. A route uses a service when its input or a send has an address of the service, such as the broker `localhost:9092`. The expectation is on a route that sends to the service, or else on one that reads from it.

In an exploration, the AI is told which services `camel infra` runs, so it can try such rules, too. An experiment with a service rule counts as tested when the service went down.

## Expectations

`expect=orders:100 within=2m` says that route `orders` completes at least 100 more exchanges within 2 minutes after the rule is added. All other expectations name what to count: `expect=<route id>:<kind><op><count>`.

   
| Op | Meaning | Met | Unmet |
| --- | --- | --- | --- |
| `>=` | at least | As soon as the count is reached | When the time is over without it |
| `<=` | at most | When the time is over | As soon as the count is higher |
| `=` | exactly | When the time is over and the count is that number | As soon as the count is higher, or when the time is over with a lower count |

-   `within=` is the time it has. By default it is the time until the rule ends: its `from` plus its `until` time, or else `camel.chaos.maxDuration`. The longest `within` is the `from` of the rule plus `camel.chaos.maxDuration`.
    
-   Before it is decided, an expectation is _pending_. The report then has `isFinal()` false. A tool must not take a PASS as decided while an expectation is pending.
    
-   An expectation is _cancelled_ when its rule is removed or changed, or the context stops, before it is decided. It is then neither met nor unmet.
    
-   An unmet expectation makes the verdict FAIL. When it is about completed exchanges (at least or exactly), the missing ones count as lost. With 100 expected and 97 completed, 3 are lost.
    
-   The route is not checked when you add the rule, as it may come later. There is a WARN when no route has that id.
    

### Expectations on the error handler

 
| Kind | What it counts in the route, after the rule is added |
| --- | --- |
| `completed` | The exchanges that completed, also after the error handler handled a failure. `orders:100` is short for `orders:completed>=100`. |
| `handled` | The completed exchanges after the error handler handled a failure: the dead letter channel, or `onException` with `handled(true)`. |
| `failed` | The exchanges that failed, also the ones marked rollback only. |
| `redeliveries` | The redelivery attempts of the error handler, in the route of the step that it tries again. |

Each exchange counts once per kind.

> **Note**
> A message in the dead letter channel counts as completed. So `expect=orders:100` can be met while every message goes to the dead letter channel. Use `handled` to check this.

For example, when redelivery should recover from a broker that fails one send in ten:

```properties
camel.chaos.rules = endpoint=kafka:orders* error rate=0.1 until=2m expect=orders:handled<=0
```

The verdict is FAIL as soon as one message goes to the dead letter channel. The reason is `route orders: 1 exchange handled by the error handler within 2m0s, at most 0 expected (rule r1)`. It is PASS when the 2 minutes are over without one.

More examples:

-   `expect=orders:handled>=5` checks that 5 messages reach the dead letter channel, also when no route reads from it.
    
-   `expect=orders:redeliveries<=30` checks that redelivery does not try too often.
    

In JSON an expectation has its `kind`, `op`, `count`, and the `value` counted so far. For completed exchanges, `completed` has the same value.

### Expectations on time and loss

These check if a route stays fast enough with a `delay` fault, and if each message arrives in the next route:

 
| Expectation | Is met when |
| --- | --- |
| `orders:meanTime<=2s` | The mean time of the exchanges in route `orders` is at most 2 seconds when the time is over. |
| `orders:maxTime<=5s` | No exchange of route `orders` took longer than 5 seconds. One that does makes it unmet at once. |
| `orders->shipping:lost<=0` (or `orders->shipping:lost=0`) | Every message that completed in route `orders` also completed in route `shipping` when the time is over. |
| `payment:duplicates<=0` (or `payment:duplicates=0`) | Route `payment` did no message twice, see [Duplicates](#_duplicates). One more than the count makes it unmet at once. |

For example, a stock service that is slow for a minute, while the orders must still ship in time:

```properties
camel.chaos.rules = \
  endpoint=http:stock* delay duration=1s..3s rate=0.3 until=1m expect=orders:meanTime<=2s within=2m;\
  endpoint=seda:shipping drop rate=0.01 until=1m expect=orders->shipping:lost<=0 within=2m
```

An unmet expectation has its reason in the report:

-   `route orders: mean 2s340ms of 118 exchanges within 2m0s, at most 2s expected (rule r1)` \* `routes orders->shipping: 1 lost (118 completed in orders, 117 in shipping) within 2m0s, at most 0 expected (rule r2): 1 lost`
    

In JSON these expectations have:

-   `spec`, the expectation as the rule has it
    
-   `count` and `value`, in milliseconds for a time
    
-   `toRoute`, the second route of a loss
    
-   `samples`, the number of exchanges that were timed, or that completed in the first route
    

#### How the time is measured

-   The time counts from when the exchange enters the route until the route is done with it for the first time: completed, handled or failed. Redeliveries in between are included.
    
-   Write any time of the rules, such as `500ms`, `2s` or `1m30s`. The op is `<=` or `>=`. With `meanTime>=1s` you can check that a delay rule slows the route.
    
-   When the route had no exchange in the time, the expectation is unmet.
    
-   There are no percentiles, such as `p99`.
    

#### How the loss is counted

The loss is the number of exchanges that completed in the first route, minus the number that completed in the second one. It is never below 0, as the second route can also get messages from elsewhere. The op is `<=` or `=`.

-   Messages that are still on their way when the time is over count as lost. So make `within=` longer than the `until=` of the faults.
    
-   Exchanges that _failed_ in the first route are not counted, as they did not complete. In an exploration, an experiment with such failures is `INCONCLUSIVE`, not `PASS`.
    
-   Exchanges that the error handler _handled_ in the first route, such as an order in the dead letter channel, are not counted either. They are not meant to reach the second route.
    
-   In the second route, a handled exchange counts as completed, as it arrived.
    
-   The messages counted as lost are added to the lost messages of the report.
    

#### Duplicates

The `duplicate` fault sends a message twice. This expectation checks that the receiving route does not do the work twice, such as taking a payment twice:

```text
endpoint=http://localhost:8080/payment duplicate rate=0.1 until=1m expect=payment:duplicates<=0 within=90s
```

-   **How a message is known**: by a key, which chaos reads when the message enters the route. The key is the body as text. When the body does not tell the messages apart, or there is no body, give the key in Simple: `key=${header.orderId}`. `key=` is only for this kind of expectation.
    
-   **What is a duplicate**: a message that completes with a key that completed in the route before.
    
-   **What is not**: a message that an idempotent consumer recognised. It sets the exchange property `CamelDuplicateMessage`, with or without `skipDuplicate`. When your route finds duplicates in another way, set this property yourself.
    
-   **Each pass counts**: the second send to a `direct` route is the same exchange again, and it counts. A redelivery that calls the route again after it completed counts, too.
    
-   **Not counted**: a message without a key, such as an empty body without `key=`, or a stream when stream caching is off.
    

The route must be in the same integration: a `platform-http` route that is called over HTTP, a `direct` or `seda` route, or a route with a stubbed input. Chaos cannot see what another system does with a duplicate. `chaos-suggest` adds this expectation when it finds such a route.

The op is `<=` or `=`. `value` is the number of duplicates, and `samples` the number of messages that completed with a key, such as `2 duplicates processed (41 completed in payment)`.

## Time and the seed

The seed fixes the random choices of each rule: which matches `rate=<probability>` fires at, the delays of a range such as `duration=100ms..2s`, and the random header values. With one thread and the same exchanges in the same order, the same seed gives the same faults.

With several threads (concurrent consumers, parallel processing), the threads decide which exchange gets which choice. So two runs with the same seed can have different reports.

### Use a rule again in another place: draw

The random choices of a rule depend on the seed and on a key. The key is its id (`r2`), or its place in a scenario or in `camel.chaos.rules` (the second rule has the key `r2`).

So when you copy rule `r2` alone to a test, it is the first rule there and makes other choices. Add `draw=` to keep the choices: `route=shipping error rate=0.2 draw=r2` with the same seed fails the same messages as rule `r2` did. The test that the Camel TUI makes of a rule (key `t`) has it.

### In a deterministic simulation test

With `camel-test-dst`, all times of chaos run in virtual time. A stall of 10 minutes takes milliseconds. Set `camel.chaos.seed` to the seed of the run, and the same seed gives the same report again, with the same times.

`ChaosLifecycleDstTest` in the tests of camel-chaos is an example to copy:

-   A route reads from a queue, and calls another system asynchronously (`DstCamel.asyncStep`). Use this for a route that is suspended or stopped while an exchange waits for the other system.
    
-   A `stall` or `lifecycle` rule takes the route down for up to 10 minutes, while a `step=` rule fails some of the calls.
    
-   The test checks in the report that no message is lost, that the number of redeliveries fits the faults, and that the route was down for exactly the duration.
    

## A rule in plain words

Each rule has a `description` in plain words. `chaos-add` and `chaos-change` print it, and it is in the list, the report, the MCP tools, `camel ask` and the Camel TUI. Use it to check that a rule does what you meant:

 
| Rule | In plain words |
| --- | --- |
| `endpoint=http:stock* error status=503 rate=0.5 until=5m` | fail half of the sends to http:stock\* with HTTP status 503, for 5 minutes |
| `endpoint=kafka:orders* delay duration=100ms..2s rate=0.2` | delay 20% of the sends to kafka:orders\* by 100 milliseconds to 2 seconds |
| `endpoint=file:inbox* drop at=poll rate=every:10 until=100` | drop 1 in 10 polls of file:inbox\*, for the next 100 polls |
| `component=kafka duplicate rate=0.05 from=+30s` | duplicate 5% of the sends to the kafka endpoints, starting after 30 seconds |
| `route=orders corrupt mode=headers rate=burst:5s/30s` | corrupt every message entering route orders with random header values, during the first 5 seconds of every 30 seconds |
| `step=enrich* error exception=java.sql.SQLException expect=orders:handled<=0` | fail every run of step enrich\* with SQLException; expects no exchanges handled by the error handler in route orders |
| `endpoint=http:stock* in=orders error status=503 rate=0.5` | fail half of the sends to http:stock\* in route orders with HTTP status 503 |
| `route=orders error rate=0.05` | fail 5% of the messages entering route orders |
| `endpoint=http:stock* error status=503 when="${header.country} == 'ES'"` | fail every send to http:stock\* with HTTP status 503, when ${header.country} == 'ES' |
| `route=poller lifecycle action=remove duration=30s repeat=3 every=1m` | remove route poller for 30 seconds, then add it back, 3 times, every 1 minute |

The words are for a person. A tool reads the `rule` and its fields.

## The model of the rules

This section is for tools that help to write rules, such as a form or an AI. The rules are described as JSON in `META-INF/org/apache/camel/chaos/chaos-model.json` in the camel-chaos JAR, and in the Camel catalog (`CamelCatalog.chaosModelJSon()`). The model has:

-   the targets, the hooks of each target, the faults of each hook, and which hooks need `at=`
    
-   the parameters of each fault, with their types and limits
    
-   the options, the kinds and ops of an expectation, and the limits
    
-   the recipes: known rules in plain words, grouped by what goes wrong
    

A recipe is a rule with placeholders (`${endpoint}`, `${rate}`), and says what to fill in: an endpoint that the routes send to, a route or a step. It also says what it does, what it can find, when not to use it, and what to watch:

```json
{
  "id": "failed-after-success",
  "group": "Downstream",
  "title": "Did the work, then failed",
  "description": "The send is made and succeeds, then the exchange fails, as when the reply is lost. The error handler sends it again, so the other side gets it twice",
  "uncovers": [
    "Duplicates: an order booked twice, a payment taken twice",
    "Whether the other side or the route is idempotent, such as with an idempotent consumer or a key the other side checks"
  ],
  "avoid": [
    "Against a real service where a duplicate costs, such as one that charges or sends mail to people",
    "With a high count: until=1 makes one send fail, which is enough to see one duplicate"
  ],
  "watch": [
    "What the other side received: two of the same",
    "The redeliveries of the step"
  ],
  "rule": "endpoint=${endpoint} error at=reply until=${until}"
}
```

The model is made from the tables of the parser, so it has what the parser accepts. A tool still adds a rule through `ChaosManager` or the CLI connector, which check it as any other rule.