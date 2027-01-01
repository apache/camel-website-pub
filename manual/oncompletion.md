# OnCompletion

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An `onCompletion` has steps that run when Camel is done with a message. Use it for work at the end that does not depend on the way that the message took through the route: write a log or an audit record, send a notification when something failed, or clean up.

> **Tip**
> Often, something simpler is enough. For the errors of a route, use [onException](exception-clause.md). For steps that must run after a part of the route, use [doFinally](../components/4.22.x/eips/doTry-eip.md).

## Example

This `onCompletion` runs for every message of the route, also when the route fails:

**Java**

```java
from("direct:start")
    .onCompletion()
        .to("log:sync")
        .to("mock:sync")
    .end() // the end of the onCompletion
    .process(new MyProcessor())
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <onCompletion>
        <to uri="log:sync"/>
        <to uri="mock:sync"/>
    </onCompletion>
    <process ref="myProcessor"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

In YAML, the `onCompletion` of one route is in a route configuration, that the route refers to:

```yaml
- routeConfiguration:
    id: myConfig
    onCompletion:
      - onCompletion:
          steps:
            - to:
                uri: log:sync
            - to:
                uri: mock:sync
- route:
    routeConfigurationId: myConfig
    from:
      uri: direct:start
      steps:
        - process:
            ref: myProcessor
        - to:
            uri: mock:result
```

## After a Success or a Failure

Use `onCompleteOnly` for the messages that worked, and `onFailureOnly` for those that failed. A route can have both, and more than one of each. They run in the reverse order, the last one first:

**Java**

```java
from("direct:start")
    .onCompletion().onFailureOnly()
        .to("log:sync")
        .to("mock:syncFail")
    .end() // the end of the onCompletion
    .onCompletion().onCompleteOnly()
        .to("log:sync")
        .to("mock:syncOK")
    .end()
    .process(new MyProcessor())
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <onCompletion onFailureOnly="true">
        <to uri="log:sync"/>
        <to uri="mock:syncFail"/>
    </onCompletion>
    <onCompletion onCompleteOnly="true">
        <to uri="log:sync"/>
        <to uri="mock:syncOK"/>
    </onCompletion>
    <process ref="myProcessor"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- routeConfiguration:
    id: myConfig
    onCompletion:
      - onCompletion:
          onFailureOnly: true
          steps:
            - to:
                uri: log:sync
            - to:
                uri: mock:syncFail
      - onCompletion:
          onCompleteOnly: true
          steps:
            - to:
                uri: log:sync
            - to:
                uri: mock:syncOK
- route:
    routeConfigurationId: myConfig
    from:
      uri: direct:start
      steps:
        - process:
            ref: myProcessor
        - to:
            uri: mock:result
```

In `onFailureOnly`, the error is in `${exception.message}`.

A message has failed when the _exchange_ still has an exception at the end:

 
| What happened to the message | Runs |
| --- | --- |
| An exception that nobody handled | `onFailureOnly` |
| `onException` with `handled(true)` or `continued(true)` | `onCompleteOnly` |
| The message went to the dead letter channel | `onCompleteOnly` |
| `doCatch` caught the exception | `onCompleteOnly` |
| [Stop](../components/4.22.x/eips/stop-eip.md) ended the route | `onCompleteOnly` |
> **Important**
> So with a dead letter channel, `onCompleteOnly` does not mean that the message was processed. In an `onCompletion` after a handled exception, `${exception.message}` still has the error: use it in an `onWhen` to tell them apart.

## When It Runs

![When an onCompletion runs: the route runs, then an onCompletion with the mode BeforeConsumer, then the reply is sent, then the consumer finishes its work, and then an onCompletion with the default mode AfterConsumer](_images/oncompletion-timeline.svg)

  
|  | After the consumer (default) | Before the consumer |
| --- | --- | --- |
| The message | A copy of the message as it was at the end of the route. Changes have no effect. | The message itself. Changes are in the reply. |
| The caller | Has its reply already | Waits until the steps are done |
| A file | Is already moved or deleted | Is still there |
| An error in these steps | Is logged, and changes nothing for the message | Fails the exchange, and the caller gets the error |

-   The steps see the headers, variables and exchange properties of the message. The property `CamelOnCompletion` is `true`.
    
-   When a route is called by another one with `direct:`, its `onCompletion` waits until the **whole** exchange is done. It then gets the message from the end of the _calling_ route.
    
-   In a [Split](../components/4.22.x/eips/split-eip.md), each part is an exchange of its own. The `onCompletion` of a route that a part is sent to runs for each part.
    

### Changing the Reply

With the mode `BeforeConsumer`, you can add a header to every reply:

**Java**

```java
from("platform-http:/orders")
    .onCompletion().modeBeforeConsumer()
        .setHeader("createdBy", constant("Someone"))
    .end()
    .to("bean:createOrder");
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <onCompletion mode="BeforeConsumer">
        <setHeader name="createdBy">
            <constant>Someone</constant>
        </setHeader>
    </onCompletion>
    <to uri="bean:createOrder"/>
</route>
```

**YAML**

```yaml
- routeConfiguration:
    id: createdBy
    onCompletion:
      - onCompletion:
          mode: BeforeConsumer
          steps:
            - setHeader:
                name: createdBy
                expression:
                  constant:
                    expression: Someone

- route:
    routeConfigurationId: createdBy
    from:
      uri: platform-http:/orders
      steps:
        - to:
            uri: bean:createOrder
```

## Only for Some Messages

With `onWhen`, the steps only run when the predicate matches. It gets the message from the end of the route:

**Java**

```java
from("direct:start")
    .onCompletion().onWhen(body().contains("Hello"))
        .to("log:sync")
        .to("mock:sync")
    .end() // the end of the onCompletion
    .to("log:original")
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <onCompletion>
        <onWhen>
            <simple>${body} contains 'Hello'</simple>
        </onWhen>
        <to uri="log:sync"/>
        <to uri="mock:sync"/>
    </onCompletion>
    <to uri="log:original"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- routeConfiguration:
    id: myConfig
    onCompletion:
      - onCompletion:
          onWhen:
            expression:
              simple:
                expression: "${body} contains 'Hello'"
          steps:
            - to:
                uri: log:sync
            - to:
                uri: mock:sync
- route:
    routeConfigurationId: myConfig
    from:
      uri: direct:start
      steps:
        - to:
            uri: log:original
        - to:
            uri: mock:result
```

## For All Routes

Outside a route, an `onCompletion` applies to all routes of the same `RouteBuilder` in Java, or of the same file in YAML:

**Java**

```java
onCompletion().to("log:global").to("mock:sync");

from("direct:start")
    .process(new MyProcessor())
    .to("mock:result");
```

**XML**

In XML, use a [route configuration](route-configuration.md), which can be in the same file:

```xml
<camel>
    <routeConfiguration>
        <onCompletion>
            <to uri="log:global"/>
            <to uri="mock:sync"/>
        </onCompletion>
    </routeConfiguration>

    <route>
        <from uri="direct:start"/>
        <process ref="myProcessor"/>
        <to uri="mock:result"/>
    </route>
</camel>
```

**YAML**

```yaml
- onCompletion:
    steps:
      - to:
          uri: log:global
      - to:
          uri: mock:sync
- route:
    from:
      uri: direct:start
      steps:
        - process:
            ref: myProcessor
        - to:
            uri: mock:result
```

To have it in every route of the application, use a [route configuration](route-configuration.md) without an id. It applies to all routes that do not select a configuration of their own, see [Default route configurations](route-configuration.md#_default_route_configurations).

It runs once for each message, also when the message goes through several of these routes with `direct:`.

> **Important**
> A route with an `onCompletion` of its own does not use _any_ of the global ones. This is also the case when the one in the route has `onCompleteOnly`, and the global one `onFailureOnly`. Define both in the route instead.

In the Java DSL, write each `onCompletion` that is outside a route, in a `RouteBuilder` or in a route configuration, as its own statement:

```java
onCompletion().onCompleteOnly().to("mock:syncOK");
onCompletion().onFailureOnly().to("mock:syncFail");
```

Do not chain them, as you can do inside a route. Outside a route, `end()` returns the same `onCompletion`, so a second one that is chained becomes a part of the first and does not run on its own.

## On Another Thread

The steps run on the thread of the consumer. So a consumer with one thread, such as the file consumer, takes the next message only when they are done. To let it go on, use `parallelProcessing`:

**Java**

```java
from("file:inbox")
    .onCompletion().parallelProcessing()
        .to("bean:auditLog")
    .end()
    .to("bean:importOrders");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <onCompletion parallelProcessing="true">
        <to uri="bean:auditLog"/>
    </onCompletion>
    <to uri="bean:importOrders"/>
</route>
```

**YAML**

```yaml
- routeConfiguration:
    id: audit
    onCompletion:
      - onCompletion:
          parallelProcessing: true
          steps:
            - to:
                uri: bean:auditLog

- route:
    routeConfigurationId: audit
    from:
      uri: file:inbox
      steps:
        - to:
            uri: bean:importOrders
```

For your own thread pool, use `executorService` with the name of its bean instead of `parallelProcessing`.

## In Java Code

A `Processor`, a bean or a component can also register something for the end of the exchange. Below the `onCompletion` is the _Unit of Work_ of the exchange, which calls each `Synchronization` when it is done:

```java
exchange.getUnitOfWork().addSynchronization(new SynchronizationAdapter() {
    @Override
    public void onComplete(Exchange exchange) {
        // it worked
    }

    @Override
    public void onFailure(Exchange exchange) {
        // exchange.getException() has the error
    }
});
```

This is how the components do their own work at the end, such as moving a file. `SynchronizationRouteAware` has callbacks for each route, too.