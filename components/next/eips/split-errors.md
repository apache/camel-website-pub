# Splitting When Parts Fail

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A part of a message can fail, such as one line of a file that has a wrong format. This page is about what happens to the other parts, and to the message. The [Split](split-eip.md) page has the basics.

## What Happens When a Part Fails

![A message of six parts, where part 3 and part 5 fail. By default, all parts are processed, and then the message fails with the last exception. With stopOnException the split stops at part 3. With maxFailedRecords 2 it stops at part 5, and with 3 the message goes on. With errorThreshold 0.3 it stops at part 3. With a dead letter channel, the two parts are sent to the dead letter queue, and the message goes on. With shareUnitOfWork as well, the whole message is sent to the queue for each failed part, and the message ends.](_images/eip/split-errors.svg)

**By default**, the Splitter processes all the parts. Then the message fails with the last exception, so the steps after the split do not run.

**An error handler that handles the exception**, such as a [Dead Letter Channel](dead-letter-channel.md), changes this. It takes care of each part that fails, and for the Splitter this part has not failed. So the message goes on after the split.

 
| You want | Use |
| --- | --- |
| The good parts, and the bad ones in a dead letter queue | A dead letter channel, and no option on the Split |
| Nothing after the first bad part | `stopOnException` |
| To accept a few bad parts, but not a file that is all wrong | `maxFailedRecords` or `errorThreshold` |
| The whole message in the dead letter queue when a part is bad | `shareUnitOfWork` with `stopOnException` |
| To decide in Java code | An `AggregationStrategy` that looks at the exception, see [Errors in the AggregationStrategy](#_errors_in_the_aggregationstrategy) |

## Stop processing in case of exception

When the 17th of 1000 rows fails, the Splitter by default processes the other 983 rows, and then the message fails.

With `stopOnException`, the Splitter stops at the 17th row, and the message fails with its exception:

**Java**

```java
from("direct:start")
    .split(body().tokenize(",")).stopOnException()
        .process(new MyProcessor())
        .to("mock:split")
    .end()
    .to("direct:cheese");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split stopOnException="true">
        <tokenize token=","/>
        <process ref="myProcessor"/>
        <to uri="mock:split"/>
    </split>
    <to uri="direct:cheese"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            stopOnException: true
            expression:
              tokenize:
                token: ","
            steps:
              - process:
                  ref: myProcessor
              - to:
                  uri: mock:split
        - to:
            uri: direct:cheese
```

When `MyProcessor` throws an exception, the Splitter does not process the rest of the parts, and the message is not sent to `direct:cheese`.

With `parallelProcessing`, other parts can be in progress at that moment, or even be done. So more parts than the ones before the failure may have been processed.

## Errors in the AggregationStrategy

An `AggregationStrategy` gets every part, also the ones that failed. The exchange that it returns is the result of the split, so the strategy decides whether the message fails. This one returns the input message, and puts the parts that failed in a header:

_Java-only: an AggregationStrategy is Java code_

```java
public class CollectFailedParts implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        return newExchange; // not used, the method with the input exchange is called
    }

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange, Exchange inputExchange) {
        if (newExchange.getException() != null) {
            String failed = inputExchange.getMessage().getHeader("failed", "", String.class);
            inputExchange.getMessage().setHeader("failed",
                    failed + newExchange.getMessage().getBody(String.class) + "\n");
        }
        return inputExchange;
    }
}
```

The message goes on after the split. When the parts 3 and 5 fail, the header `failed` has these two.

A strategy that only combines the bodies can hide errors, or not: it often returns the first exchange, so the message fails when the first part failed, and goes on when any other part failed. So look at `newExchange.getException()` in each strategy that you write.

## Stopping a split early

By default, the Splitter goes through all the parts. The [Stop](stop-eip.md) EIP inside the split block ends only the current split message, and the Splitter goes on with the next part. With `stopOnException`, the Stop EIP ends the whole split instead: the Splitter routes no more parts, and the steps after the split are not run either, as the exchange is stopped.

The `CamelSplitComplete` property is set by the Splitter on each part. Setting it in the route does not end the split.

To read only the first lines of a large file and go on with the route, do not split it. Read the lines in a processor or bean from the body as a stream, and close the stream:

```java
from("file:inbox")
    .process(exchange -> {
        List<String> lines = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new InputStreamReader(
                exchange.getMessage().getBody(InputStream.class), StandardCharsets.UTF_8))) {
            String line;
            while (lines.size() < 10 && (line = reader.readLine()) != null) {
                lines.add(line);
            }
        }
        exchange.setVariable("firstLines", lines);
    })
    .to("direct:next");
```

The body of the File consumer is the file, and each `getBody(InputStream.class)` opens the file again, so the body is still the whole file for the rest of the route.

## Error handling with maxFailedRecords and errorThreshold

The `stopOnException` option is all-or-nothing: a single failure stops the entire split. For more fine-grained control, the Splitter provides two error threshold options that let processing continue through some failures while stopping when the error rate becomes unacceptable.

### maxFailedRecords

The `maxFailedRecords` option sets the maximum number of failed split items before aborting. Processing continues as long as the failure count stays below this threshold. When the threshold is reached, the splitter stops and sets an exception on the exchange.

**Java**

```java
from("direct:start")
    .split(body()).maxFailedRecords(5)
        .process(exchange -> {
            // processing logic that may throw exceptions
        })
        .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split maxFailedRecords="5">
        <simple>${body}</simple>
        <process ref="myProcessor"/>
        <to uri="mock:result"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            maxFailedRecords: 5
            expression:
              simple:
                expression: "${body}"
            steps:
              - process:
                  ref: myProcessor
              - to:
                  uri: mock:result
```

In this example, the first 4 failures are tolerated and processing continues. When the 5th failure occurs, the splitter stops and the exchange will have an exception set.

### errorThreshold

The `errorThreshold` option sets the maximum allowed failure ratio as a fraction between 0.0 and 1.0. After each failure, the ratio of failed items to total processed items is calculated. If this ratio meets or exceeds the threshold, the splitter stops.

**Java**

```java
from("direct:start")
    .split(body()).errorThreshold(0.5)
        .process(exchange -> {
            // processing logic that may throw exceptions
        })
        .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split errorThreshold="0.5">
        <simple>${body}</simple>
        <process ref="myProcessor"/>
        <to uri="mock:result"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            errorThreshold: 0.5
            expression:
              simple:
                expression: "${body}"
            steps:
              - process:
                  ref: myProcessor
              - to:
                  uri: mock:result
```

In this example, if 50% or more of the processed items have failed, the splitter stops.

Both `maxFailedRecords` and `errorThreshold` can be combined. The splitter stops when either threshold is exceeded.

When the splitter stops because a threshold is reached, the exchange keeps the original input message and has the exception set, the same as with `stopOnException`.

> **Important**
> Only a part that fails for the Splitter counts. When an error handler handles the exception, such as a dead letter channel or `onException` with `handled`, or a `doCatch` in the split, the part counts as a success and the threshold is never reached.

> **Important**
> The `stopOnException` option is mutually exclusive with `maxFailedRecords` and `errorThreshold`. You cannot use `stopOnException` together with either of these options.

> **Note**
> When error thresholds are configured, individual item exceptions are cleared from sub-exchanges after being recorded in the `SplitResult`. This means a custom `AggregationStrategy` will not see individual item exceptions — use the `SplitResult` exchange property to access failure details instead.

> **Note**
> When using `errorThreshold` with `parallelProcessing`, the failure ratio may vary slightly between runs because the ratio is calculated as failures are reported, and the order in which parallel items complete is non-deterministic. For deterministic abort behavior with parallel processing, prefer `maxFailedRecords` (absolute count) over `errorThreshold` (ratio).

### SplitResult

When `maxFailedRecords` or `errorThreshold` is configured, the splitter makes a `SplitResult` object available as an exchange property (`CamelSplitResult`) after the split completes. This provides structured information about the outcome:

```java
Exchange result = template.send("direct:start",
        e -> e.getIn().setBody(myItems));

SplitResult splitResult = result.getProperty(Exchange.SPLIT_RESULT, SplitResult.class);
if (splitResult != null) {
    int total = splitResult.getTotalItems();       // total items (or chunks when group() is used)
    int success = splitResult.getSuccessCount();   // successful items
    int failures = splitResult.getFailureCount();  // failed items
    boolean aborted = splitResult.isAborted();     // true if a threshold was exceeded

    // inspect individual failures
    for (SplitResult.Failure failure : splitResult.getFailures()) {
        int index = failure.index();               // 0-based index of failed item
        Exception ex = failure.exception();        // the exception that occurred
    }
}
```

## Sharing unit of work

By default, each part has a unit of work of its own. For the error handler, the original message of a part is the part, and so this is what a dead letter channel with `useOriginalMessage` sends to the dead letter queue.

When the message is a success or a failure as a whole, you want the whole message in the dead letter queue instead. For this, share the unit of work of the message with its parts, and stop at the first part that fails:

**Java**

```java
errorHandler(deadLetterChannel("mock:dead").useOriginalMessage()
        .maximumRedeliveries(3).redeliveryDelay(0));

from("direct:start")
    .to("mock:a")
    // share unit of work in the splitter, which tells Camel to propagate failures from
    // processing the split messages back to the result of the splitter, which allows
    // it to act as a combined unit of work
    .split(body().tokenize(",")).shareUnitOfWork().stopOnException()
        .to("mock:b")
        .to("direct:line")
    .end()
    .to("mock:result");

from("direct:line")
    .to("log:line")
    .process(new MyProcessor())
    .to("mock:line");
```

**XML**

```xml
<camel>
  <!-- define error handler as DLC, with use original message enabled -->
  <routeConfiguration>
    <errorHandler>
      <deadLetterChannel deadLetterUri="mock:dead" useOriginalMessage="true">
        <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="0"/>
      </deadLetterChannel>
    </errorHandler>
  </routeConfiguration>

  <route>
    <from uri="direct:start"/>
    <to uri="mock:a"/>
    <!-- share unit of work in the splitter, which tells Camel to propagate failures from
         processing the split messages back to the result of the splitter, which allows
         it to act as a combined unit of work -->
    <split shareUnitOfWork="true" stopOnException="true">
      <tokenize token=","/>
      <to uri="mock:b"/>
      <to uri="direct:line"/>
    </split>
    <to uri="mock:result"/>
  </route>

  <!-- route for processing each split line -->
  <route>
    <from uri="direct:line"/>
    <to uri="log:line"/>
    <process ref="myProcessor"/>
    <to uri="mock:line"/>
  </route>
</camel>
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: mock:dead
      useOriginalMessage: true
      redeliveryPolicy:
        maximumRedeliveries: 3
        redeliveryDelay: "0"
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:a
        - split:
            shareUnitOfWork: true
            stopOnException: true
            expression:
              tokenize:
                token: ","
            steps:
              - to:
                  uri: mock:b
              - to:
                  uri: direct:line
        - to:
            uri: mock:result

- route:
    from:
      uri: direct:line
      steps:
        - to:
            uri: log:line
        - process:
            ref: myProcessor
        - to:
            uri: mock:line
```

This is what happens when a part fails:

1.  The error handler tries the part again, up to three times.
    
2.  It sends the original message to the dead letter queue. As the unit of work is shared, this is the whole message and not the part.
    
3.  The Splitter stops, because of `stopOnException`.
    
4.  The message ends. It is not sent to `mock:result`.
    

> **Important**
> Without `stopOnException`, the Splitter goes on with the other parts, and each part that fails sends the whole message to the dead letter queue again. A message with five bad parts is then five times in the queue.

The parts that were processed before the failure are not undone. When the whole message is sent again from the dead letter queue, they are processed again. An [Idempotent Consumer](idempotentConsumer-eip.md) in the split can skip them.

With a shared unit of work, the on completions of the message (such as the consumer committing or rolling back the file) run when the Splitter is done, with its outcome. A split message sent to an asynchronous endpoint such as `seda` hands over only the on completions that the split message added itself; use `waitForTaskToComplete=Always` on the endpoint to make the split wait for it.

## See Also

-   [Split](split-eip.md)
    
-   [Splitting Big Messages](split-streaming.md)
    
-   [Dead Letter Channel](dead-letter-channel.md)
    
-   [Error Handler](../../../manual/error-handler.md)