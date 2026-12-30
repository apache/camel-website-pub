# Poll Enrich

Camel supports the [Content Enricher](http://www.enterpriseintegrationpatterns.com/DataEnricher.html) from the [EIP patterns](enterprise-integration-patterns.md).

![An enricher receives a basic message, gets the missing data from a resource, and sends on the enriched message](_images/eip/DataEnricher.gif)

In Camel the Content Enricher can be done in several ways:

-   Using [Enrich](enrich-eip.md) EIP, [Poll Enrich](#), or [Poll](poll-eip.md) EIP
    
-   Using a [Message Translator](message-translator.md)
    
-   Using a [Processor](../../../manual/processor.md) with the enrichment programmed in Java
    
-   Using a [Bean](bean-eip.md) EIP with the enrichment programmed in Java
    

The most natural Camel approach is using [Enrich](enrich-eip.md) EIP, which comes as two kinds:

-   [Enrich](enrich-eip.md) EIP: This is the most common content enricher that uses a `Producer` to obtain the data. It is usually used for [Request Reply](requestReply-eip.md) messaging, for instance, to invoke an external web service.
    
-   [Poll Enrich](#) EIP: Uses a [Polling Consumer](polling-consumer.md) to obtain the additional data. It is usually used for [Event Message](event-message.md) messaging, for instance, to read a file or download a file using [FTP](../ftp-component.md).
    

> **Note**
> This page documents the Poll Enrich EIP.

## Options

The Poll Enrich eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the endpoint URI to poll-enrich from. |  | ExpressionDefinition |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **aggregationStrategy** | Sets the AggregationStrategy to be used to merge the reply from the external service, into a single outgoing message. By default Camel will use the reply from the external service as outgoing message, but keeps the headers of the incoming message that the reply does not have. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | This option can be used to explicitly declare the method name to use, when using POJOs as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If this option is false then the aggregate method is not used if there was no data to enrich. If this option is true then null values is used as the oldExchange (when no data to enrich), when using POJOs as the AggregationStrategy. |  | String |
| **aggregateOnException** | If this option is false then the aggregate method is not used if there was an exception thrown while trying to retrieve the data to enrich from the resource. Setting this option to true allows end users to control what to do if there was an exception in the aggregate method. | false | Boolean |
| **timeout** | Timeout in millis when polling from the external service. A negative value waits until a message is available (could block indefinitely). Zero attempts to receive immediately without waiting. A positive value waits up to the given timeout. As the default (-1) can block indefinitely, it is recommended to set a timeout. | \-1 | String |
| **cacheSize** | Sets the maximum size used by the ConsumerCache which is used to cache and reuse consumers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **ignoreInvalidEndpoint** | Whether to ignore an invalid endpoint URI when trying to create a consumer with that endpoint. | false | Boolean |
| **allowOptimisedComponents** | Whether to allow components to optimise if they are PollDynamicAware. | true | Boolean |
| **autoStartComponents** | Whether to auto startup components when poll enricher is starting up. | true | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Poll Enrich EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what the consumer of its endpoint receives | The message the consumer of the endpoint receives, with the default aggregation strategy, or null when none came before the timeout. With variableReceive it goes into the variable, and the body stays as it was.
-   With `variableReceive` set: `unchanged`
    

Not known when `aggregationStrategy` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Poll Enrich eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |

## Content enrichment using Poll Enrich EIP

`pollEnrich` uses a [Polling Consumer](polling-consumer.md) to obtain the additional data. It is usually used for [Event Message](event-message.md) messaging, for instance, to read a file or download a file using FTP.

The `pollEnrich` works just the same as `enrich`, however, as it uses a [Polling Consumer](polling-consumer.md), we have three methods when polling:

-   `receive`: Waits until a message is available and then returns it. **Warning** that this method could block indefinitely if no messages are available.
    
-   `receiveNoWait`: Attempts to receive a message exchange immediately without waiting and returning `null` if a message exchange is not available yet.
    
-   `receive(timeout)`: Attempts to receive a message exchange, waiting up to the given timeout to expire if a message is not yet available. Returns the message or `null` if the timeout expired.
    

### Poll Enrich with timeout

It is good practice to use timeout value.

By default, Camel will use the `receive` which may block until there is a message available. It is therefore recommended to always provide a timeout value, to make this clear that we may wait for a message until the timeout is hit.

You can pass in a timeout value that determines which method to use:

-   if timeout is `-1` or other negative number then `receive` is selected (**Important:** the `receive` method may block if there is no message)
    
-   if timeout is `0` then `receiveNoWait` is selected
    
-   otherwise, `receive(timeout)` is selected
    

The timeout values are in milliseconds.

For example, to read the file `data.txt` from the inbox directory, waiting up to 10 seconds for it. Without an `AggregationStrategy`, the body of the polled message becomes the message body, so here the content of the file. The message keeps its own headers and gets the headers of the polled message (such as `CamelFileName`), which win when both have the same header:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .pollEnrich("file:inbox?fileName=data.txt", 10000)
  .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <pollEnrich timeout="10000">
    <constant>file:inbox?fileName=data.txt</constant>
  </pollEnrich>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - pollEnrich:
            timeout: "10000"
            expression:
              constant:
                expression: file:inbox?fileName=data.txt
        - to:
            uri: mock:result
```

### Poll Enrich with Dynamic Endpoints

Both `enrich` and `pollEnrich` supports using dynamic uris computed based on information from the current `Exchange`.

For example, the body is an order as a Map, and the route reads the file of its customer into the variable `customer`, so the order stays the body:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
  .pollEnrich().simple("file:customers?fileName=${body[customer]}.json&noop=true&idempotent=false")
    .timeout(5000).variableReceive("customer")
  .log("Order ${body[orderId]} for customer ${variable.customer}");
```

```xml
<route>
  <from uri="direct:order"/>
  <pollEnrich timeout="5000" variableReceive="customer">
    <simple>file:customers?fileName=${body[customer]}.json&amp;noop=true&amp;idempotent=false</simple>
  </pollEnrich>
  <log message="Order ${body[orderId]} for customer ${variable.customer}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - pollEnrich:
            expression:
              simple:
                expression: "file:customers?fileName=${body[customer]}.json&noop=true&idempotent=false"
            timeout: "5000"
            variableReceive: customer
        - log:
            message: "Order ${body[orderId]} for customer ${variable.customer}"
```

`noop=true` leaves the customer file where it is: without it, the file is moved into `customers/.camel` once it was read. `idempotent=false` lets the file be read again: `noop=true` alone turns on `idempotent`, so the endpoint remembers each file it has read and skips it the next time. Both options are needed. Otherwise, the next order of the same customer finds no file. The timeout ends the wait when there is no file: without a timeout, `pollEnrich` waits until the file is there, as the default timeout is `-1`. When no file is found within the timeout, the variable is `null`. The variable holds the content of the file as text: to read its fields, unmarshal it, such as `unmarshal` with `json` and both `variableSend` and `variableReceive` set to `customer`, and then `${variable.customer[name]}`.

Or to `pollEnrich` from an endpoint that uses a header to indicate a SEDA queue name:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .pollEnrich().simple("seda:${header.queueName}")
  .to("direct:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <pollEnrich>
    <simple>seda:${header.queueName}</simple>
  </pollEnrich>
  <to uri="direct:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - pollEnrich:
            expression:
              simple:
                expression: "seda:${header.queueName}"
        - to:
            uri: direct:result
```

> **Tip**
> See the `cacheSize` option for more details on _how much cache_ to use depending on how many or few unique endpoints are used.

### Using Poll Enrich

The content enricher (`pollEnrich`) retrieves additional data from a _resource endpoint_ in order to enrich an incoming message (contained in the _original exchange_).

An `AggregationStrategy` is used to combine the original exchange and the _resource exchange_. The first parameter of the `AggregationStrategy.aggregate(Exchange, Exchange)` method corresponds to the original exchange, the second parameter the resource exchange.

Here’s an example for implementing an `AggregationStrategy`, which merges the two data together as a `String` with colon separator:

```java
public class ExampleAggregationStrategy implements AggregationStrategy {

    public Exchange aggregate(Exchange original, Exchange resource) {
        // this is just an example, for real-world use-cases the
        // aggregation strategy would be specific to the use-case

        if (resource == null) {
            return original;
        }
        Object oldBody = original.getIn().getBody();
        Object newBody = resource.getIn().getBody();
        original.getIn().setBody(oldBody + ":" + newBody);
        return original;
    }

}
```

You then use the `AggregationStrategy` with the `pollEnrich` in the following example, where Camel will poll a file (timeout 10 seconds). The `AggregationStrategy` is then used to merge the file with the existing `Exchange`.

-   Java
    
-   XML
    
-   YAML
    

```java
AggregationStrategy aggregationStrategy = ...

from("direct:start")
  .pollEnrich("file:inbox?fileName=data.txt", 10000, aggregationStrategy)
  .to("mock:result");
```

```xml
<bean id="myStrategy" class="com.foo.ExampleAggregationStrategy"/>

<route>
  <from uri="direct:start"/>
  <pollEnrich timeout="10000" aggregationStrategy="myStrategy">
    <constant>file:inbox?fileName=data.txt</constant>
  </pollEnrich>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - pollEnrich:
            aggregationStrategy: myStrategy
            timeout: "10000"
            expression:
              constant:
                expression: file:inbox?fileName=data.txt
        - to:
            uri: mock:result
```

### Using Poll Enrich with Rest DSL

You can also use `pollEnrich` with [Rest DSL](../../../manual/rest-dsl.md) to, for example, download a file from [AWS S3](../aws2-s3-component.md) as the response of an API call.

-   Java
    
-   XML
    
-   YAML
    

```java
rest("/report")
  .get("/{id}/report")
    .to("direct:report");

from("direct:report")
  .pollEnrich("aws2-s3:xavier-dev?amazonS3Client=#s3client&deleteAfterRead=false&fileName=report-file.pdf", 5000);
```

```xml
<rest path="/report">
    <get path="/{id}/report">
      <to uri="direct:report"/>
    </get>
</rest>

<route>
  <from uri="direct:report"/>
    <pollEnrich timeout="5000">
        <constant>aws2-s3:xavier-dev?amazonS3Client=#s3client&amp;deleteAfterRead=false&amp;fileName=report-file.pdf</constant>
    </pollEnrich>
</route>
```

```yaml
- rest:
    path: /report
    get:
      - path: /{id}/report
        to:
          uri: direct:report

- route:
    from:
      uri: direct:report
      steps:
        - pollEnrich:
            expression:
              constant:
                expression: "aws2-s3:xavier-dev?amazonS3Client=#s3client&deleteAfterRead=false&fileName=report-file.pdf"
            timeout: "5000"
```

The timeout (5000 milliseconds) ends the wait when the file is not in the bucket; without a timeout, `pollEnrich` waits until it is there.

Notice that the enriched endpoint is a constant, however, Camel also supports dynamic endpoints which is covered next.

### Using Poll Enrich with file based components

When using `poll` or `pollEnrich` with the file based components, then the `eagerMaxMessagesPerPoll` option has changed default from `false` to `true` from **Camel 4.13** onwards. Only use-cases where you need to sort the files first, requires to explicit set the option `eagerMaxMessagesPerPoll=false` to make Camel scan for all files first before sorting, and then `poll` or `pollEnrich` will then pick the top file after the sorting.

This improves performance for use-cases without need for sorting first.

#### When the polled file is moved or deleted

`pollEnrich` hands the completion of the polled file over to the exchange that called it. The file is moved (by default to the `.camel` folder), deleted, or left in place with `noop=true`, only when that exchange completes. A read lock, when one is configured, is held until then too. Until that exchange completes, the consumer keeps the file in progress, so no other `pollEnrich` gets it again, from the same exchange or from another exchange that polls the same endpoint at the same time. With a timeout of `0`, that other exchange gets no file (a `null` body).

#### The file name of a dynamic uri

With the file based components (file, ftp, ftps, sftp, smb and azure-files), Camel reuses one endpoint for every message, and the consumer evaluates the `fileName` option when it looks for the file:

-   A `fileName` that uses the file functions, such as `${file:onlyname.noext}` or `${date:file:yyyyMMdd}`, is evaluated for each file found, as these functions read that file.
    
-   Any other `fileName` is evaluated on the message being enriched: its body, headers, variables and exchange properties.
    

The example of the customer file in [Poll Enrich with Dynamic Endpoints](#_poll_enrich_with_dynamic_endpoints) uses a field of the body, `${body[customer]}`, in its `fileName`.

> **Note**
> Before Camel 4.24, `${body}` in the `fileName` was the file found, not the message being enriched, and only the headers, variables and exchange properties of the message could be used. With an older version, put the value in a header or a variable first.

To evaluate the whole uri on the message instead, with an endpoint for each file name, set `allowOptimisedComponents` to `false`.

#### Reading all the files of a directory

Each call of `pollEnrich` returns one message: one file, one mail of `imap`, or one JMS message. It does not read all the files of the directory. To read them all on demand, call it in a loop, as shown below, which works the same way for mails and JMS messages.

To read every file on a schedule, make the file consumer the input of the route, and set how often it polls with the `delay` option. To get all the files of a poll in one message, use the [Aggregate](aggregate-eip.md) EIP with `completionFromBatchConsumer`.

To read all the files on demand, call `pollEnrich` with a timeout in a [Loop](loop-eip.md) that runs while the body is not `null`. When no file is left, `pollEnrich` sets the body to `null` after the timeout, and the loop ends. The loop checks the body before the first call too, so the message must have a body when the loop starts:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer:files?repeatCount=1")
    .setBody(constant("start"))
    .loopDoWhile(body().isNotNull())
        .pollEnrich("file:inbox", 1000)
        .filter(body().isNotNull())
            .to("direct:processFile")
        .end()
    .end()
    .log("All files are processed");
```

```xml
<route>
    <from uri="timer:files?repeatCount=1"/>
    <setBody>
        <constant>start</constant>
    </setBody>
    <loop doWhile="true">
        <simple>${body} != null</simple>
        <pollEnrich timeout="1000">
            <constant>file:inbox</constant>
        </pollEnrich>
        <filter>
            <simple>${body} != null</simple>
            <to uri="direct:processFile"/>
        </filter>
    </loop>
    <log message="All files are processed"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:files
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: start
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${body} != null"
            steps:
              - pollEnrich:
                  expression:
                    constant:
                      expression: file:inbox
                  timeout: "1000"
              - filter:
                  expression:
                    simple:
                      expression: "${body} != null"
                  steps:
                    - to:
                        uri: direct:processFile
        - log:
            message: All files are processed
```

> **Note**
> In this loop, the files are not moved one by one. Every file that the loop polls stays in `inbox` until the timer exchange completes, after the loop, and keeps its read lock, if one is configured. For many or large files, make the file consumer the input of the route instead.

To move each file when it is read, poll in a route that `enrich` calls. `enrich` sends a copy of the exchange to that route, and the copy completes at the end of that route, so the file is moved there. Read the file in that route, as with `convertBodyTo`: once the file is moved, the body can no longer be read from `inbox`. This loads the file into memory, and the file is already moved when `direct:processFile` runs, so a failure there does not roll it back:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer:files?repeatCount=1")
    .setBody(constant("start"))
    .loopDoWhile(body().isNotNull())
        .enrich("direct:pollOne")
        .filter(body().isNotNull())
            .to("direct:processFile")
        .end()
    .end()
    .log("All files are processed");

from("direct:pollOne")
    .pollEnrich("file:inbox", 1000)
    .convertBodyTo(String.class);
```

```xml
<route>
    <from uri="timer:files?repeatCount=1"/>
    <setBody>
        <constant>start</constant>
    </setBody>
    <loop doWhile="true">
        <simple>${body} != null</simple>
        <enrich>
            <constant>direct:pollOne</constant>
        </enrich>
        <filter>
            <simple>${body} != null</simple>
            <to uri="direct:processFile"/>
        </filter>
    </loop>
    <log message="All files are processed"/>
</route>

<route>
    <from uri="direct:pollOne"/>
    <pollEnrich timeout="1000">
        <constant>file:inbox</constant>
    </pollEnrich>
    <convertBodyTo type="java.lang.String"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:files
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: start
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${body} != null"
            steps:
              - enrich:
                  expression:
                    constant:
                      expression: direct:pollOne
              - filter:
                  expression:
                    simple:
                      expression: "${body} != null"
                  steps:
                    - to:
                        uri: direct:processFile
        - log:
            message: All files are processed
- route:
    from:
      uri: direct:pollOne
      steps:
        - pollEnrich:
            expression:
              constant:
                expression: file:inbox
            timeout: "1000"
        - convertBodyTo:
            type: java.lang.String
```

## See More

-   [Poll EIP](poll-eip.md)
    
-   [Enrich EIP](enrich-eip.md)