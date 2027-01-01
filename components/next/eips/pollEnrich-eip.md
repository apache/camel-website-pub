# Poll Enrich

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Poll Enrich EIP fetches one message from a place, such as a file or a queue, and adds it to the message that you have. It is the [Content Enricher](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DataEnricher.html) from the [EIP patterns](enterprise-integration-patterns.md).

![An enricher receives a basic message, gets the missing data from a resource, and sends on the enriched message](_images/eip/DataEnricher.gif)

## Example

The body is an order as a `Map`. The route reads the file of its customer into the [variable](../../../manual/variables.md) `customer`, and the order stays the body:

**Java**

```java
from("direct:order")
    .pollEnrich().simple("file:customers?fileName=${body[customer]}.json"
            + "&noop=true&idempotent=false")
        .timeout(5000).variableReceive("customer")
    .log("Order ${body[orderId]} for customer ${variable.customer}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <pollEnrich timeout="5000" variableReceive="customer">
    <simple>file:customers?fileName=${body[customer]}.json&amp;noop=true&amp;idempotent=false</simple>
  </pollEnrich>
  <log message="Order ${body[orderId]} for customer ${variable.customer}"/>
</route>
```

**YAML**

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

-   `noop=true` leaves the file in the folder. Otherwise, it is moved to `customers/.camel`.
    
-   `idempotent=false` lets Camel read the file again for the next order. With `noop=true` alone, each file is only read once.
    
-   `timeout` is important. See [below](#_poll_enrich_with_timeout).
    

The variable has the content of the file as text. To read its fields, [unmarshal](unmarshal-eip.md) it as JSON, with `variableSend` and `variableReceive` set to `customer`. Then `${variable.customer[name]}` works.

## Which One to Use

 
| Use | When |
| --- | --- |
| [Enrich](enrich-eip.md) | You ask another system and it answers, such as a web service, a database or another route |
| [Poll](poll-eip.md) | You fetch one message from a place, such as a file or a queue, and it replaces the body |
| Poll Enrich | The same, but you want to merge the message with the one that you have |
| [To](to-eip.md) | You ask another system, and the answer replaces the body, or goes into a variable |

To add a value that is in the message already, use [Set Body](setBody-eip.md) or [Set Header](setHeader-eip.md). See also [Message Translator](message-translator.md).

## Always Set a Timeout

 
| `timeout` | What happens when there is no message |
| --- | --- |
| 5000 | Camel waits up to 5 seconds, and then the body is `null` |
| 0 | Camel does not wait. The body is `null`. |
| \-1 | Camel waits until there is a message. This can be for ever. |

The default is **\-1**, so without a `timeout`, a file that is not there stops the route.

With `variableReceive`, the variable is `null`, and the body stays. With an aggregation strategy, the second exchange is `null`.

## Merge the Two Messages

To make a new body from both messages, write a method that takes both bodies. The second one is `null` when there was no message:

_Java-only: the bean_

```java
@BindToRegistry("merger")
public class Merger {

    public String merge(String original, String resource) {
        return resource == null ? original : original + ":" + resource;
    }
}
```

Camel only calls it without a message when `aggregationStrategyMethodAllowNull` is `true`:

**Java**

```java
from("direct:start")
    .pollEnrich().constant("file:inbox?fileName=data.txt").timeout(10000)
        .aggregationStrategy("merger").aggregationStrategyMethodAllowNull(true)
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <pollEnrich timeout="10000" aggregationStrategy="merger"
              aggregationStrategyMethodAllowNull="true">
    <constant>file:inbox?fileName=data.txt</constant>
  </pollEnrich>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - pollEnrich:
            timeout: 10000
            aggregationStrategy: merger
            aggregationStrategyMethodAllowNull: true
            expression:
              constant:
                expression: file:inbox?fileName=data.txt
        - to:
            uri: mock:result
```

When you need the headers too, implement `AggregationStrategy`, as for [Enrich](enrich-eip.md#_merging_the_reply_with_an_aggregation_strategy). Its second exchange can be `null` here.

Without a strategy and without `variableReceive`, the fetched message replaces the body. The message keeps its own headers, and gets the headers of the fetched message.

## Which File Comes First

Each call reads one file. When there are several and you did not give a `fileName`, it is the first one that Camel finds. To get the oldest one, sort the files, and set `eagerMaxMessagesPerPoll=false`. Otherwise, Camel stops looking after the first file, and there is nothing to sort:

```text
file:inbox?sortBy=file:modified&eagerMaxMessagesPerPoll=false
```

This is the same for the components `ftp`, `sftp`, `smb` and `azure-files`.

## When the File Is Moved or Deleted

The file is moved, or deleted with `delete=true`, when the route is done with the message, and not right after the file is read. When the route fails, the file stays where it is, and can be read again.

Until then, no other `pollEnrich` gets this file, also not a second one for the same message.

## Expressions in the File Name

 
| In `fileName` | It is evaluated on |
| --- | --- |
| `${body}`, `${header.id}`, `${variable.name}` | The message that you have |
| `${file:onlyname.noext}`, `${date:file:yyyyMMdd}` and other file functions | Each file that Camel finds, to see if it is the right one |

Camel uses one endpoint for all these files. To have one for each name, set `allowOptimisedComponents` to `false`.

> **Note**
> Before Camel 4.24, `${body}` was the file. With an older version, put the value in a header or a variable first.

## Read All the Files of a Folder

Each call of `pollEnrich` returns one message: one file, one mail of `imap`, or one JMS message. It does not read all the files of the directory. To read them all on demand, call it in a loop, as shown below, which works the same way for mails and JMS messages.

To read every file on a schedule, make the file consumer the input of the route, and set how often it polls with the `delay` option. To get all the files of a poll in one message, use the [Aggregate](aggregate-eip.md) EIP with `completionFromBatchConsumer`.

To read all the files on demand, call `pollEnrich` with a timeout in a [Loop](loop-eip.md) that runs while the body is not `null`. When no file is left, `pollEnrich` sets the body to `null` after the timeout, and the loop ends. The loop checks the body before the first call too, so the message must have a body when the loop starts:

**Java**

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

**XML**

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

**YAML**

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

**Java**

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

**XML**

```xml
<routes>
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
</routes>
```

**YAML**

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

## A File as the Answer of a Web Service

For this, [Poll](poll-eip.md#_using_poll_with_rest_dsl) is easier. That page has an example with the Rest DSL and AWS S3.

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