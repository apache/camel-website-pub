# Error Handler

Camel supports pluggable [ErrorHandler](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/spi/ErrorHandler.html) strategies to deal with errors processing an [Event Driven Consumer](../components/next/eips/messaging-concepts.md#_event_driven_consumer).

Use the error handler together with the [Exception Clause](exception-clause.md), which handles specific exceptions in the [DSL](dsl.md). This combination is the recommended way to handle errors.

Related to error handling is the [Try Catch Finally](try-catch-finally.md) DSL, which you can use directly in a route, like the try catch finally of the Java language.

Error handlers can be applied to all the routes of a `RouteBuilder` or to a specific route, as the examples below show. The routes of a `RouteBuilder` inherit its error handler.

## How the error handler deals with a failure

When a step of a route fails, the error handler of the route takes over. It finds the matching `onException`, redelivers the failed step as long as the redelivery policy allows, and then decides how the exchange ends:

![When a step fails, the error handler matches an onException, redelivers the failed step while the policy allows, runs the steps of the onException or else the dead letter endpoint, and then the exchange completes, continues or fails](_images/error-handler-flow.svg)

A redelivery runs the step that failed again, not the whole route (see [retrying an entire route](#_how_do_i_retry_processing_a_message_from_a_certain_point_back_or_an_entire_route)). The [Exception Clause](exception-clause.md) explains how Camel selects the `onException`, and what `handled` and `continued` do.

## The provided Error Handlers

Camel provides these error handlers out of the box:

  
| Error handler | What it does with a failure | Choose it when |
| --- | --- | --- |
| [DefaultErrorHandler](#_defaulterrorhandler) (the default) | No redelivery by default. Logs the failure at ERROR, and the exception goes back to the caller. | The caller or the consumer should see the failure: an HTTP client gets an error response, and a consumer can roll back, so that a message broker can redeliver the message. |
| [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) | No redelivery by default. Moves the message to the dead letter endpoint and handles the exception: the caller gets no exception. | Failed messages should be kept (in a queue, a file or a table) to look at or to retry later, while the consumer goes on with the next messages. |
| NoErrorHandler | No redelivery and no `onException`: the exception goes back to the caller as it is. | A route that another route calls, when the calling route should deal with the failure (see [Error handling across routes](#_error_handling_across_routes)). |
| TransactionErrorHandler | As the DefaultErrorHandler, and a failure that is not handled rolls the transaction back. | The route is transacted: Camel uses it for a route with `transacted` (see the [Transactional Client](../components/4.22.x/eips/transactional-client.md) EIP). |

### DefaultErrorHandler

The DefaultErrorHandler is the default error handler in Camel. It supports redelivery and the [Exception Clause](exception-clause.md) like the [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md), but it has no dead letter endpoint. By default it does not redeliver, logs the failure at ERROR level, and gives the exception back to the caller. The rest of the route does not run.

In this route, an exception in the `validateOrder` bean goes back to the consumer, which answers the HTTP client with an error:

**Java**

```java
from("platform-http:/myservice/order")
  .to("bean:validateOrder")
  .to("jms:queue:order");
```

**XML**

```xml
<route>
    <from uri="platform-http:/myservice/order"/>
    <to uri="bean:validateOrder"/>
    <to uri="jms:queue:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/myservice/order
      steps:
        - to:
            uri: bean:validateOrder
        - to:
            uri: jms:queue:order
```

Add an `onException` to answer in another way. This one catches `org.apache.camel.ValidationException` and gives a fixed answer:

**Java**

```java
onException(ValidationException.class)
  .handled(true)
  .transform(constant("INVALID ORDER"));

from("platform-http:/myservice/order")
  .to("bean:validateOrder")
  .to("jms:queue:order");
```

**XML**

```xml
<camel>
    <routeConfiguration>
        <onException>
            <exception>org.apache.camel.ValidationException</exception>
            <handled>
                <constant>true</constant>
            </handled>
            <transform>
                <constant>INVALID ORDER</constant>
            </transform>
        </onException>
    </routeConfiguration>

    <route>
        <from uri="platform-http:/myservice/order"/>
        <to uri="bean:validateOrder"/>
        <to uri="jms:queue:order"/>
    </route>
</camel>
```

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.ValidationException
    handled:
      constant:
        expression: "true"
    steps:
      - transform:
          expression:
            constant:
              expression: INVALID ORDER
- route:
    from:
      uri: platform-http:/myservice/order
      steps:
        - to:
            uri: bean:validateOrder
        - to:
            uri: jms:queue:order
```

As the exception is marked as `handled`, the client gets the text `INVALID ORDER` as a normal answer. The message does not go to the JMS queue. See the [difference between `handled` and `continued`](exception-clause.md#_what_is_the_difference_between_handled_and_continued).

### Dead Letter Channel

The Dead Letter Channel can redeliver the message a number of times before it moves the message to the dead letter endpoint. By default it does not redeliver (`maximumRedeliveries=0`): it handles the exception, moves the message to the dead letter endpoint, and does not log the failure.

You configure the dead letter endpoint to use:

```java
errorHandler(deadLetterChannel("log:dead"));
```

### No Error Handler

The no error handler is to be used for disabling error handling.

**Java**

```java
errorHandler(noErrorHandler());
```

**XML**

```xml
<route>
    <errorHandler>
        <noErrorHandler/>
    </errorHandler>
    <from uri="direct:start"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    errorHandler:
      noErrorHandler: {}
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:result
```

### TransactionErrorHandler

The TransactionErrorHandler is the default error handler in Camel for transacted routes.

> **Tip**
> If you have marked a route as transacted using the **transacted** DSL then Camel will automatically use a TransactionErrorHandler. It will try to lookup the global/per route configured error handler and use it if it supports transactions (such as `springTransactionErrorHandler()` or `jtaTransactionErrorHandler()`). If not Camel will automatically create a temporary TransactionErrorHandler that overrules the default error handler. This is convention over configuration.

## Features support by various Error Handlers

Here is a breakdown of which features are supported by the Error Handler(s):

 
| Feature | Supported by the following Error Handler |
| --- | --- |
| all scopes | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| onException | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| onWhen | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| continued | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| handled | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| Custom ExceptionPolicy | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| useOriginalBody | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| retryWhile | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| onRedelivery | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| RedeliveryPolicy | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| asyncDelayedRedelivery | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| redeliverWhileStopping | DefaultErrorHandler, TransactionErrorHandler, Dead Letter Channel |
| dead letter queue | Dead Letter Channel |
| onPrepareFailure | DefaultErrorHandler, Dead Letter Channel |

See [Exception Clause](exception-clause.md) documentation for additional documentation of the features above.

## An Error thrown by a processor

A plain `Processor` (in `process(…​)`, in `bean(…​)` for a bean that is a `Processor`, or a producer that is not an `AsyncProcessor`) may throw an `Error` instead of an exception. The same rules apply to an `Error` of the expression of a `recipientList`, of the expression of a `split` with `synchronous=true`, of the watermark expression of a `split` (it fails that item), of the `AggregationStrategy` of a `split`, `multicast` or `recipientList` (also when its `timeout` is called), of the iterator of a `split` with `streaming()`, of the `AggregationStrategy` of an `enrich` or `pollEnrich`, of a data type transformer, of a transformer or validator of the input or output type of a route (`inputType`, `outputType`), and of a plain `Processor` of a transacted exchange in a step without an error handler of its own (such as in a `doTry` block):

 
| Thrown by the processor | What happens |
| --- | --- |
| An `Error` that is not a `VirtualMachineError`, such as `AssertionError`, `LinkageError` (`NoClassDefFoundError`, `ExceptionInInitializerError`) or a custom `Error` | The exchange fails with it (wrapped in a `CamelExecutionException`), and the error handler handles it as any other failure: redelivery, `onException`, `doCatch` and a dead letter channel get it. `onException(Exception.class)` and `doCatch(Exception.class)` also match it; to treat it differently, match it on its class, such as `onException(AssertionError.class)` For the `AggregationStrategy` of an `enrich` or `pollEnrich`, the exchange fails with a `CamelExchangeException` caused by the `Error` (not wrapped in a `CamelExecutionException`), as for an exception of the strategy, and the resource is released as failed |
| A `VirtualMachineError`, such as `OutOfMemoryError`, `StackOverflowError` or `InternalError` | The exchange fails with it too, but Camel does not recover from it on its own (the JVM may no longer be in a consistent state): there is no redelivery, a dead letter channel does not get it, a circuit breaker does not call its fallback, a load balancer does not fail over (unless its `failover` names the error or a supertype), the error thresholds of a split do not swallow it, and a sequential multicast or split stops at the output that fails with it, as with `stopOnException` (with `parallelProcessing`, the outputs already submitted still run, and the exchange still fails with it, unless the output fails after the multicast or split has completed, such as on its `timeout`). Only an `onException` or a `doCatch` that names it or a supertype handles it, as a Java `catch`: `Throwable`, `Error`, `VirtualMachineError` or its own class; `onException(Exception.class)` and `doCatch(Exception.class)` do not. Such an `onException` is redelivered only when it says so, and does not hand the exchange to the dead letter channel. `doFinally` runs, as a Java `finally`. When nothing handles it, it is logged once at ERROR, the caller gets the failure, and a consumer that pulls work in a loop (a polling consumer, `timer`, `seda`) stops until the route is restarted, with its health check DOWN (a consumer that fetches messages in batches may first route the rest of the batch it has already fetched) |

To move a message whose processing overflows the stack to a dead letter endpoint, and go on with the next messages, name the error:

```java
onException(StackOverflowError.class)
    .handled(true)
    .to(ExchangePattern.InOnly, "jms:queue:dead");
```

Name `StackOverflowError` rather than `VirtualMachineError`: while the JVM is short of memory, many messages can fail with an `OutOfMemoryError`, and each one would be moved to the dead letter endpoint.

An application with strict reliability needs should not rely on Camel to react to a `VirtualMachineError`. Camel does not restart a route, a pod or the JVM after one: that is the choice of the application or of the platform it runs on. For an `OutOfMemoryError` that the JVM raises, `-XX:+ExitOnOutOfMemoryError` or `-XX:+CrashOnOutOfMemoryError` stop the JVM at once, before any Camel code runs: there is no log from Camel and no time for the inflight exchanges (these options do not cover a `StackOverflowError`, or an `OutOfMemoryError` that code throws itself). To log the error and then shut down gracefully, an application can react to the failed exchange with an event notifier:

```java
AtomicBoolean stopping = new AtomicBoolean();
camelContext.getManagementStrategy().addEventNotifier(new EventNotifierSupport() {
    @Override
    public void notify(CamelEvent event) {
        if (event instanceof CamelEvent.ExchangeFailedEvent failed
                && ObjectHelper.getVirtualMachineError(failed.getExchange().getException()) != null
                && stopping.compareAndSet(false, true)) {
            // stop once, on another thread: the inflight exchanges get the shutdown timeout to complete
            new Thread(() -> {
                camelContext.stop();
                System.exit(1);
            }).start();
        }
    }
});
```

`template.send(…​)`, `template.request(…​)` and `template.asyncSend(…​)` return the failed exchange (or its future) without throwing the exception; `sendBody(…​)` and `requestBody(…​)` throw a `CamelExecutionException` that holds the `Error`, unless the failure was handled (such as by a dead letter channel, `onException(…​).handled(true)` or `doCatch`).

## Errors in the consumer

The error handler of a route, `onException` and `doTry` only see errors of an exchange that is being routed. A consumer can also fail before there is an exchange: when it connects, lists files, polls or receives a message. Such an error does not reach the error handler of the route.

By default, the consumer gives the error to its `ExceptionHandler`, which logs it at WARN level and ignores it. A polling consumer then tries again at the next poll. The `exceptionHandler` option of the endpoint sets a custom `org.apache.camel.spi.ExceptionHandler`.

### Bridging to the error handler of the route

With `bridgeErrorHandler=true` on the endpoint, the consumer sends such errors to the error handler of the route:

-   The consumer creates a new exchange with the exception set, and the log message as the body.
    
-   There is no redelivery: the exchange is marked as redelivery exhausted.
    
-   The exchange is processed synchronously, in its own unit of work.
    

Then `onException` or a dead letter channel handles the error as any other failure. With Camel Main or Spring Boot, `camel.main.endpointBridgeErrorHandler=true` turns it on for all endpoints.

**Java**

```java
onException(Exception.class)
    .handled(true)
    .log("Cannot read the inbox: ${exception.message}");

from("file:inbox?directoryMustExist=true&autoCreate=false&bridgeErrorHandler=true")
    .to("direct:orders");
```

**XML**

```xml
<camel>
    <routeConfiguration>
        <onException>
            <exception>java.lang.Exception</exception>
            <handled>
                <constant>true</constant>
            </handled>
            <log message="Cannot read the inbox: ${exception.message}"/>
        </onException>
    </routeConfiguration>

    <route>
        <from uri="file:inbox?directoryMustExist=true&amp;autoCreate=false&amp;bridgeErrorHandler=true"/>
        <to uri="direct:orders"/>
    </route>
</camel>
```

**YAML**

```yaml
- onException:
    exception:
      - java.lang.Exception
    handled:
      constant:
        expression: "true"
    steps:
      - log:
          message: "Cannot read the inbox: ${exception.message}"
- route:
    from:
      uri: file:inbox
      parameters:
        directoryMustExist: true
        autoCreate: false
        bridgeErrorHandler: true
      steps:
        - to:
            uri: direct:orders
```

Only a consumer that tells Camel about the error can bridge it, and the consumer must extend `DefaultConsumer`. Some components need another option first: the FTP components only report a failed connect or login with `throwExceptionOnConnectFailed=true`. Other components handle their errors themselves:

-   JMS refuses `bridgeErrorHandler`: a message that fails already goes to the error handler of the route. Use the `exceptionHandler` or `exceptionListener` option for connection errors.
    
-   Kafka has its own `pollOnError` option, see [Consumer error handling](../components/4.22.x/kafka-component.md#_consumer_error_handling).
    

### Retry and back off in a polling consumer

A [scheduled polling](scheduled-polling.md) consumer (such as `file`, `ftp` or `sql`) has more options for errors of the poll:

-   `pollStrategy` is a custom `org.apache.camel.spi.PollingConsumerPollStrategy`. Its `rollback` method gets the error of a failed poll. It returns `true` to poll again at once, or `false` (the default) to give the error to the exception handler and wait for the next poll.
    
-   `backoffErrorThreshold` and `backoffMultiplier` make the consumer skip polls after a number of failed polls in a row. For example, with `backoffErrorThreshold=3&backoffMultiplier=10`, after 3 failed polls in a row the consumer skips the next 9 polls, then tries again.
    
-   `backoffIdleThreshold` does the same after a number of polls that found nothing.
    

## Scopes

The error handler is scoped as either:

-   Global - the routes of the same `RouteBuilder` in Java, the routes of the same file in YAML, or the routes of the `<camelContext>` in classic Spring XML. It is not global to the `CamelContext`: to share an error handler among all routes, use a [route configuration](route-configuration.md).
    
-   Route - _Individually per route_
    

The [Exception Clause](exception-clause.md#_scopes) has the same scopes.

The following example shows how you can register a global error handler for the `RouteBuilder`:

_Java-only: RouteBuilder with global error handler_

```java
RouteBuilder builder = new RouteBuilder() {
    public void configure() {
        errorHandler(deadLetterChannel("seda:error"));

        // here is our regular route
        from("seda:a").to("seda:b");
    }
};
```

The following example shows how you can register a route specific error handler:

_Java-only: RouteBuilder with route-specific error handler_

```java
RouteBuilder builder = new RouteBuilder() {
    public void configure() {
        // this route is using a nested error handler
        from("seda:a")
            // here we configure the error handler
            .errorHandler(deadLetterChannel("seda:error"))
            // and we continue with the routing here
            .to("seda:b");

        // this route will use the default error handler
        from("seda:b").to("seda:c");
    }
};
```

## Error handling across routes

When a route calls another route, such as with [Direct](../components/4.22.x/direct-component.md), a failure in the called route is dealt with by the error handler of the called route, the route where it happened: its redeliveries, its `onException` clauses and its dead letter channel. Once that error handler is done with the failure, the error handlers of the calling routes do not deal with it again: they do not redeliver, and their `onException` clauses do not run for it. This also applies when the called route has only the default error handler, without any `onException`. An exception that escapes a `doTry` block of the called route is the one case that differs, as described below.

An `onException` defined for all the routes of a `RouteBuilder`, or in a [route configuration](route-configuration.md), is part of the error handler of each route it applies to. When it applies to the called route, it runs there, once, and not again in the calling route. When the called route is in another `RouteBuilder`, the `onException` of the calling route’s `RouteBuilder` does not run for its failure.

What the calling route sees depends on what the error handler of the called route did with the failure:

-   not handled (the default error handler, or an `onException` that does not handle it): the calling route fails with the exception, and its next steps do not run. An exception thrown from an `onException` of the called route is no different: the calling route fails with it, and its `onException` clauses do not run for it.
    
-   handled (a dead letter channel, or an `onException` with `handled(true)`): the calling route does not fail, and its next steps do not run either. The reply is the message as the called route left it.
    
-   continued (an `onException` with `continued(true)`): the calling route continues with its next steps.
    

An exception that escapes a [doTry …​ doCatch …​ doFinally](try-catch-finally.md) block of the called route (an exception that no `doCatch` catches, or that a `doCatch` or `doFinally` block throws) is different. The error handler of a route is not in use for the steps of such a block, so the error handler of the called route does not deal with this exception: no redelivery, no `onException` and no dead letter channel of the called route. The error handler of the calling route deals with it instead, as if it failed in the calling route: the `onException` clauses of the calling route run (also one defined for all the routes of its `RouteBuilder`), and a redelivery of the calling route calls the whole called route again.

The same applies with [SEDA](../components/4.22.x/seda-component.md) when the calling route waits for the called route to complete (`InOut`).

With the [inline routes](rest-dsl.md#_inline_rest_dsl_as_a_single_route) of the Rest DSL (the default), a `direct` route that a REST service calls and that is inlined is part of the REST route, not a called route. An exception that escapes a `doTry` block of that `direct` route then fails the exchange, and no `onException` runs for it, as in any single route. Without inline routes, the error handler of the REST route deals with it, as described above.

To deal with the failure in the calling route instead, either:

-   Turn off the error handler of the called route with `errorHandler(noErrorHandler())`. The failure then goes to the error handler of the calling route, as if it happened there, so its `onException` clauses run. The called route has no redeliveries and no `onException` of its own then, and a redelivery of the calling route sends the message to the called route again, so the whole called route runs again, as shown in [retrying an entire route](#_how_do_i_retry_processing_a_message_from_a_certain_point_back_or_an_entire_route).
    
-   Call the route from a [doTry …​ doCatch](try-catch-finally.md) in the calling route. The `doCatch` catches the exception that the called route fails with, once the error handler of the called route is done with it.
    

In the example below, the error handler of the `direct:inventory` route redelivers a failure up to 3 times. When the last attempt fails too, the `doCatch` of the `direct:order` route catches the exception and sets the reply:

**Java**

```java
from("direct:order")
    .doTry()
        .to("direct:inventory")
    .doCatch(IOException.class)
        .setBody(constant("Inventory not available"))
    .end();

from("direct:inventory")
    .errorHandler(defaultErrorHandler().maximumRedeliveries(3).redeliveryDelay(1000))
    .bean("inventory", "reserve");
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <doTry>
        <to uri="direct:inventory"/>
        <doCatch>
            <exception>java.io.IOException</exception>
            <setBody>
                <constant>Inventory not available</constant>
            </setBody>
        </doCatch>
    </doTry>
</route>

<route>
    <errorHandler>
        <defaultErrorHandler>
            <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="1000"/>
        </defaultErrorHandler>
    </errorHandler>
    <from uri="direct:inventory"/>
    <bean ref="inventory" method="reserve"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - doTry:
            steps:
              - to:
                  uri: direct:inventory
              - doCatch:
                  exception:
                    - java.io.IOException
                  steps:
                    - setBody:
                        expression:
                          constant:
                            expression: Inventory not available
- route:
    errorHandler:
      defaultErrorHandler:
        redeliveryPolicy:
          maximumRedeliveries: 3
          redeliveryDelay: "1000"
    from:
      uri: direct:inventory
      steps:
        - bean:
            ref: inventory
            method: reserve
```

## XML and YAML based configuration

Java DSL uses fluent builders to configure the error handler. XML and YAML DSL use an `<errorHandler>` element (`errorHandler:` in YAML) on the route or in a [route configuration](route-configuration.md).

Spring XML files can also configure the error handler with `errorHandlerRef`, see [Spring XML](spring-xml-extensions.md#_error_handler).

> **Tip**
> **Error Handler Hierarchy** The error handlers are inherited, so if you only have set a global error handler, then it is used everywhere. But you can override this in a route and use another error handler.

In this example, we configure a [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) on the route that should redeliver at most 3 times and use a little delay before retrying.

The route fails on purpose when an order is not reserved: a [Filter](../components/4.22.x/eips/filter-eip.md) with [Throw Exception](../components/4.22.x/eips/throwException-eip.md) in it. After the redeliveries, the order goes to the dead letter endpoint. Any exception does the same, such as one that a bean or a processor throws.

**XML**

```xml
<route>
    <errorHandler>
        <deadLetterChannel deadLetterUri="mock:dead">
            <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="250"/>
        </deadLetterChannel>
    </errorHandler>
    <from uri="direct:in"/>
    <filter>
        <simple>${header.status} != 'reserved'</simple>
        <throwException exceptionType="java.lang.IllegalStateException" message="Order ${header.orderId} is not reserved"/>
    </filter>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    errorHandler:
      deadLetterChannel:
        deadLetterUri: mock:dead
        redeliveryPolicy:
          maximumRedeliveries: 3
          redeliveryDelay: "250"
    from:
      uri: direct:in
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.status} != 'reserved'"
            steps:
              - throwException:
                  exceptionType: java.lang.IllegalStateException
                  message: "Order ${header.orderId} is not reserved"
        - to:
            uri: mock:result
```

## Using the transactional error handler

The transactional error handler uses Spring transactions (camel-spring) or JTA (camel-jta).

See [Transactional Client](../components/4.22.x/eips/transactional-client.md) that has many samples for how to use and transactional behavior and configuration with this error handler.

## How do I retry failed messages forever?

If you want to keep the bad message in the original system (such as a message broker), then you are also blocking the following messages that has arrived on the queue after the bad message.

For example with [ActiveMQ](../components/4.22.x/activemq-component.md), Camel will retry consuming a message up til 6 times before its moved to the default dead letter queue on the broker (this is ActiveMQ broker specific).

If you configure the [Default Error Handler](#_defaulterrorhandler) or [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) to use `maximumRedeliveries = -1` then Camel will retry forever.

> **Important**
> Beware that there is a difference between letting Camel retry processing a message, such as Camel fails to route a message to an external system (producer) vs consuming messages from a messaging system that offers redelivery such as [ActiveMQ](../components/4.22.x/activemq-component.md). The latter allows to roll back the entire message and attempt processing the same message again from Camel.

If an external system such as [ActiveMQ](../components/4.22.x/activemq-component.md) is redelivering a message, then Camel enriches the message with headers that mark this.

The `CamelRedeliveryCounter` contains the number of times it has been redelivered. The `CamelRedelivered` contains a boolean if its redelivered or if it is the first time the message is processed.

See also [Transactional Client](../components/4.22.x/eips/transactional-client.md).

## How do I retry processing a message from a certain point back or an entire route

By default, Camel will perform any redelivery (retry) attempts from the point of failure. So if you want to retry from a point before this, you would need to split up your route.

In the example below we have 2 routes (`direct:start`, `direct:sub`). In case of a failure anywhere in the `direct:sub` route, then the entire route is retried. This happens because we have instructed the `direct:sub` route to not use any error handler (e.g. the no error handler). Then we link the routes using the [Direct](../components/4.22.x/direct-component.md) component by calling the sub route from the 1st route.

**Java**

```java
// in case of io exception then try to redeliver up till 2 times
// (do not use any delay due faster unit testing)
onException(IOException.class)
    .maximumRedeliveries(2).redeliveryDelay(0);

from("direct:start")
    .to("mock:a")
    // call sub route (using direct)
    .to("direct:sub")
    .to("mock:c");

from("direct:sub")
    // disable error handler, so the entire route can be retried in case of redelivery
    .errorHandler(noErrorHandler())
    .to("mock:b")
    .bean("myProcessor");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <onException>
        <exception>java.io.IOException</exception>
        <redeliveryPolicy maximumRedeliveries="2" redeliveryDelay="0"/>
    </onException>
    <to uri="mock:a"/>
    <to uri="direct:sub"/>
    <to uri="mock:c"/>
</route>

<route>
    <errorHandler>
        <noErrorHandler/>
    </errorHandler>
    <from uri="direct:sub"/>
    <to uri="mock:b"/>
    <process ref="myProcessor"/>
</route>
```

**YAML**

```yaml
- onException:
    # in case of io exception then try to redeliver up till 2 times
    # (do not use any delay due faster unit testing)
    exception:
      - java.io.IOException
    redeliveryPolicy:
      maximumRedeliveries: 2
      redeliveryDelay: "0"
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - to:
            uri: direct:sub
        - to:
            uri: mock:c
- route:
    errorHandler:
      noErrorHandler: {}
    from:
      uri: direct:sub
      steps:
        - to:
            uri: mock:b
        - process:
            ref: myProcessor
```

The code above is based on a unit test, and as you can see the processor below is configured to fail the first 2 attempts. So that means the entire `direct:sub` route is redelivered, meaning that the `mock:b` endpoint receives the incoming message again.

```java
public static class MyProcessor implements Processor {

    private int counter;

    @Override
    public void process(Exchange exchange) throws Exception {
        // use a processor to simulate error in the first 2 calls
        if (counter++ < 2) {
            throw new IOException("Forced");
        }
        exchange.getIn().setBody("Bye World");
    }
}
```