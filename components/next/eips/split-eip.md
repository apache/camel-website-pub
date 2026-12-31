# Split

How can we process a message if it contains multiple elements, each of which may have to be processed in a different way?

![A new order with three items goes through a splitter, and comes out as three messages with an order item each](_images/eip/Sequencer.gif)

Use a Splitter to break out the composite message into a series of individual messages, each containing data related to one item.

The [Splitter](http://www.enterpriseintegrationpatterns.com/patterns/messaging/Sequencer.html) from the [EIP patterns](enterprise-integration-patterns.md) allows you to split a message into a number of pieces and process them individually.

This page shows how to split, and how to put the parts together again. Two more pages go with it:

-   [Splitting Big Messages](split-streaming.md): streaming, big XML files, groups of lines, and going on where the last run stopped
    
-   [Splitting When Parts Fail](split-errors.md): what happens when a part fails, and how to stop, tolerate some errors, or treat the message as a whole
    

## Options

The Split eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression that returns the value to use for splitting. The result can be an Iterator, Iterable, Array, Collection, Map, NodeList, or a delimited String. |  | ExpressionDefinition |
| **delimiter** | Delimiter used in splitting messages. Can be turned off using the value false. To force not splitting then the delimiter can be set to single to use the value as a single list. The default value is comma. | , | String |
| **aggregationStrategy** | Reference to the AggregationStrategy to assemble the replies from the split messages into a single outgoing message. By default Camel uses the original incoming message. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | The method name to use when using a POJO as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If true then null is used as the oldExchange when there is no data to aggregate, when using POJOs as the AggregationStrategy. | false | Boolean |
| **parallelAggregate** | **Deprecated** If enabled then the aggregate method on AggregationStrategy can be called concurrently. Notice that this would require the implementation of AggregationStrategy to be implemented as thread-safe. By default this is false meaning that Camel synchronizes the call to the aggregate method. Though in some use-cases this can be used to achieve higher performance when the AggregationStrategy is implemented as thread-safe. | false | Boolean |
| **parallelProcessing** | If enabled then processing each split message occurs concurrently. The caller thread still waits until all messages are fully processed before it continues. | false | Boolean |
| **synchronous** | When enabled then the same thread is used to continue routing after the split is complete, even if parallel processing is enabled. | false | Boolean |
| **streaming** | When enabled then the splitter splits the original message on-demand, and each split message is processed one by one. This reduces memory usage as the splitter does not split all messages first. In streaming mode the total size (exchange property CamelSplitSize) is only known on the last split message, and replies are aggregated in the order they come back. | false | Boolean |
| **stopOnException** | If enabled then stops further split processing if an exception or failure occurred during processing of a split message, and the caused exception will be thrown. It also stops when the exception was handled by the error handler, such as by onException. The default behavior is to not stop but continue processing till the end. | false | Boolean |
| **timeout** | Total timeout in millis when using parallel processing. If the splitter has not been able to process all replies within the given timeframe, then the timeout triggers and the splitter breaks out and continues. Tasks that are still running when the timeout is reached may continue to run. | 0 | String |
| **executorService** | Reference to a custom thread pool to use for parallel processing. Setting this option implies parallel processing. |  | ExecutorService |
| **onPrepare** | Reference to a processor for preparing the exchange to be sent. Can be used to deep-clone messages that should be sent. |  | Processor |
| **shareUnitOfWork** | Shares the unit of work with the parent and each of the split messages. By default each split exchange has its own individual unit of work. | false | Boolean |
| **group** | Groups N split messages into a single message with a java.util.List body. This allows processing items in chunks instead of one at a time. |  | Integer |
| **errorThreshold** | Sets the error threshold as a fraction (0.0-1.0) of failed items before aborting the split operation. For example, 0.1 means abort if more than 10% of items fail. When the threshold is exceeded, a org.apache.camel.CamelExchangeException is thrown. This option is mutually exclusive with stopOnException. When set, individual item failures are tracked but processing continues until the threshold is exceeded. Note: When combined with parallelProcessing, the failure ratio may vary between runs because parallel items complete in non-deterministic order. For deterministic abort behavior with parallel processing, prefer maxFailedRecords (absolute count) over errorThreshold (ratio). |  | Double |
| **maxFailedRecords** | Sets the maximum number of failed records before aborting the split operation. When the count is exceeded, a org.apache.camel.CamelExchangeException is thrown. This option is mutually exclusive with stopOnException. Can be combined with errorThreshold: processing aborts when either threshold is exceeded. |  | Integer |
| **resumeStrategy** | Sets a ResumeStrategy for resume-from-last-position support. The watermark key must also be configured via watermarkKey. |  | ResumeStrategy |
| **watermarkKey** | Sets the key to use in the watermark store. |  | String |
| **watermarkExpression** | Sets a Simple expression to evaluate on each completed sub-exchange to determine the new watermark value. When set, enables value-based watermarking instead of index-based. The expression is evaluated using the Simple language. |  | String |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Split EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | The body as it was before the split, unless an aggregationStrategy is set.
Not known when `aggregationStrategy` is set.

 |
| **Steps** | `unknown` | Each part of what the expression gives, such as an element of a List or a line of text. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Split eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSplitIndex** | A split counter that increases for each Exchange being split. The counter starts from 0. |  | int |
| **CamelSplitComplete** | Whether this Exchange is the last. |  | boolean |
| **CamelSplitSize** | The total number of Exchanges that was split. This property is not applied for stream based splitting, except for the very last message because then Camel knows the total size. |  | int |
| **CamelSplitResult** | The result of a Splitter EIP operation with error thresholds, providing structured failure details. |  | SplitResult |
| **CamelSplitWatermark** | The current watermark value from the watermark store, set before split processing begins. |  | String |

## Using Split

The following example shows how to take a request from the `direct:a` endpoint, then split into sub messages, which each are sent to the `direct:b` endpoint.

The example splits the message body using a tokenizer to split into lines using the new-line character as separator.

**Java**

```java
from("direct:a")
    .split(body().tokenize("\n"))
        .to("direct:b");
```

**XML**

```xml
<route>
  <from uri="direct:a"/>
  <split>
    <tokenize token="\n"/>
    <to uri="direct:b"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - split:
            expression:
              tokenize:
                token: "\n"
            steps:
              - to:
                  uri: direct:b
```

The route above, drawn by Camel:

![Diagram: from direct:a to a split of the body by line, with direct:b in it](_images/eip/route-split.png)

### Splitting the message body

A common use case is to split a list/set/collection/map, array, or something that is iterable from the message body.

The Split EIP will by default split the message body based on the value type:

-   `java.util.Collection`: splits by each element from the collection/list/set.
    
-   `java.util.Map`: splits by each `Map.Entry` from the map. A JSON object unmarshalled into a `Map` is therefore split into its fields.
    
-   `Object[]`: splits the array by each element
    
-   `Iterator`: splits by the iterator
    
-   `Iterable`: splits by the iterable
    
-   `org.w3c.dom.NodeList`: splits the XML document by each element from the list
    
-   `String`: splits the string value by comma as separator
    

For any other type, the message body is not split, and instead used _as-is_, meaning that the Split EIP will be split into a single message (the same).

To not split the value, whatever its type, set `delimiter` to `single`: the whole value, such as a `Map` or a `List`, is then the body of one split message.

To use this with the splitter, you should _just_ use body as the expression:

**Java**

```java
from("direct:splitUsingBody")
    .split(body())
        .to("mock:result");
```

**XML**

In XML, you use [Simple](../../4.22.x/languages/simple-language.md) to refer to the message body:

```xml
<route>
  <from uri="direct:splitUsingBody"/>
  <split>
     <simple>${body}</simple>
     <to uri="mock:result"/>
  </split>
</route>
```

**YAML**

In YAML, you use [Simple](../../4.22.x/languages/simple-language.md) to refer to the message body:

```yaml
- route:
    from:
      uri: direct:splitUsingBody
      steps:
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:result
```

### Splitting with a delimiter

The Split EIP has special support for splitting using a delimiter, instead of using [Tokenize](../../4.22.x/languages/tokenize-language.md) language.

The first example can also be done as follows:

**Java**

```java
from("direct:a")
    .split(body()).delimiter("\n")
        .to("direct:b");
```

**XML**

```xml
<route>
  <from uri="direct:a"/>
  <split delimiter="\n">
    <simple>${body}</simple>
    <to uri="direct:b"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - split:
            delimiter: "\n"
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:b
```

### Splitting with an expression

The splitter can use any [Expression](../../../manual/expression.md), so you could use any of the supported languages such as [Simple](../../4.22.x/languages/simple-language.md), [XPath](../../4.22.x/languages/xpath-language.md), [JSonPath](../../4.22.x/languages/jsonpath-language.md), [Groovy](../../4.22.x/languages/groovy-language.md) to perform the split.

**Java**

```java
from("activemq:my.queue")
    .split(xpath("//foo/bar"))
        .to("file:some/directory");
```

**XML**

```xml
<route>
    <from uri="activemq:my.queue"/>
    <split>
        <xpath>//foo/bar</xpath>
        <to uri="file:some/directory"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:my.queue
      steps:
        - split:
            expression:
              xpath:
                expression: //foo/bar
            steps:
              - to:
                  uri: file:some/directory
```

When you split with XPath, each part is evaluated as its own document, with the node as its root element. An XPath inside the split, for example to set a variable from the part, starts a relative path at that document, above the root element: `@sku` finds nothing there, and gives empty text with no error. Start the path at the root element instead:

**Java**

```java
Namespaces ns = new Namespaces("s", "urn:acme:stock");

from("direct:stock")
    .split(xpath("//s:item", ns))
        // not @sku or s:available: they start above the item element
        .setVariable("sku", xpath("/*/@sku", String.class, ns))
        .setVariable("available", xpath("/s:item/s:available", String.class, ns))
        .to("mock:item");
```

**XML**

```xml
<routes xmlns="http://camel.apache.org/schema/xml-io" xmlns:s="urn:acme:stock">
  <route>
    <from uri="direct:stock"/>
    <split>
      <xpath>//s:item</xpath>
      <!-- not @sku or s:available: they start above the item element -->
      <setVariable name="sku">
        <xpath resultType="String">/*/@sku</xpath>
      </setVariable>
      <setVariable name="available">
        <xpath resultType="String">/s:item/s:available</xpath>
      </setVariable>
      <to uri="mock:item"/>
    </split>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - split:
            expression:
              xpath:
                expression: //s:item
                namespace:
                  - key: s
                    value: urn:acme:stock
            steps:
              # not @sku or s:available: they start above the item element
              - setVariable:
                  name: sku
                  expression:
                    xpath:
                      expression: /*/@sku
                      resultType: String
              - setVariable:
                  name: available
                  expression:
                    xpath:
                      expression: /s:item/s:available
                      resultType: String
                      namespace:
                        - key: s
                          value: urn:acme:stock
              - to:
                  uri: mock:item
```

See [XPath inside a Split](../languages/xpath-language.md#_xpath_inside_a_split) for more.

### Splitting with parallel processing

You can enable parallel processing with Split EIP so each split message is processed by its own thread in parallel.

The example below enabled parallel mode:

**Java**

```java
from("direct:a")
  .split(body()).parallelProcessing()
    .to("direct:b")
    .to("direct:c")
    .to("direct:d");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <split parallelProcessing="true">
        <simple>${body}</simple>
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - split:
            parallelProcessing: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
```

> **Important**
> When parallel processing is enabled, then the Camel routing engin will continue processing using last used thread from the parallel thread pool. However, if you want to use the original thread that called the splitter, then make sure to enable the synchronous option as well.

With `parallelProcessing`, the split messages are processed in parallel, but the `AggregationStrategy` aggregates them one at a time. So do the slow work in the steps of the Split, and not in the `AggregationStrategy`.

### Ending a Split block

You may want to continue routing the exchange after the Split EIP. In Java DSL you need to use `end()` to mark where split ends, and where other EIPs can be added to continue the route.

In the example below then sending to mock:result happens after the Split EIP has finished. In other words, the message should finish splitting the entire message before the message continues.

**Java**

```java
from("direct:a")
  .split(body()).parallelProcessing()
    .to("direct:b")
    .to("direct:c")
    .to("direct:d")
  .end()
  .to("mock:result");
```

**XML**

And in XML its intuitive as `</split>` marks the end of the block:

```xml
<route>
    <from uri="direct:a"/>
    <split parallelProcessing="true">
        <simple>${body}</simple>
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </split>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - split:
            parallelProcessing: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

### What is returned from Split EIP when its complete

The Splitter will by default return the original input message.

You can control this by using a custom `AggregationStrategy`.

This is when no part fails. See [Splitting When Parts Fail](split-errors.md) for what happens otherwise.

> **Note**
> An [Aggregate](aggregate-eip.md) EIP inside the split block does not change what the Split EIP returns. The aggregator works on copies of the split messages, and sends the combined message to its own outputs. That message never becomes the result of the Split EIP. To combine the split messages into the result, use the `AggregationStrategy` of the Split EIP, as shown in [Aggregating](#_aggregating).

### Doing something after the last split message

The split messages are copies of the input message, and the Splitter returns the original input message when it is complete. So a header, property or variable that you set while processing a split message is gone after the split.

To do something once all the messages are split, such as logging how many lines a file had, use a [Filter](filter-eip.md) inside the split that matches only the last split message. The exchange property `CamelSplitComplete` is `true` for the last split message, and `CamelSplitSize` holds the total number of split messages. This also works in streaming mode, where `CamelSplitSize` is only set on the last split message (unless the iterator only finds its end after the last element, see [Reading one element at a time](split-streaming.md#_reading_one_element_at_a_time)).

**Java**

```java
from("file:inbox")
    .split(body().tokenize("\n")).streaming()
        .to("direct:line")
        .filter(exchangeProperty(Exchange.SPLIT_COMPLETE))
            .log("File ${file:name} done: ${exchangeProperty.CamelSplitSize} lines")
        .end()
    .end();
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <split streaming="true">
        <tokenize token="\n"/>
        <to uri="direct:line"/>
        <filter>
            <simple>${exchangeProperty.CamelSplitComplete}</simple>
            <log message="File ${file:name} done: ${exchangeProperty.CamelSplitSize} lines"/>
        </filter>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - split:
            expression:
              tokenize:
                token: "\n"
            streaming: true
            steps:
              - to:
                  uri: direct:line
              - filter:
                  expression:
                    simple:
                      expression: "${exchangeProperty.CamelSplitComplete}"
                  steps:
                    - log:
                        message: "File ${file:name} done: ${exchangeProperty.CamelSplitSize} lines"
```

### What the split messages share

Each split message is a new `Exchange`, which is a copy of the input exchange with the split part as its message body. The copy is shallow: the headers, attachments, exchange properties and variables are copied into new maps, but their values are not copied.

-   Setting or removing a header, property or variable in a split message does not affect the other split messages, or the input message.
    
-   A mutable value is the same object in all the split messages and in the input message. For example, when an exchange property holds an `AtomicInteger` or a `List` before the split, all the split messages update the same instance. The change is also visible after the split. With parallel processing, such an object must be thread-safe.
    
-   The split parts are not copied either. When the body is a `List` of objects, each split message gets the object of the list as its body. A change to that object is also visible in the input message that the Split EIP returns.
    

To give each split message its own copy, use `onPrepare` with a `Processor` that makes a deep copy. The processor is called for each split message, before it is routed:

**Java**

```java
from("direct:start")
    .split(body()).onPrepare(new DeepCopyOrder())
        .to("direct:order")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split onPrepare="deepCopyOrder">
        <simple>${body}</simple>
        <to uri="direct:order"/>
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
            expression:
              simple:
                expression: "${body}"
            onPrepare: deepCopyOrder
            steps:
              - to:
                  uri: direct:order
- beans:
    - name: deepCopyOrder
      type: com.example.DeepCopyOrder
```

In XML and YAML, `onPrepare` refers to the `Processor` bean by its name in the registry. A processor that copies the body could look like this:

_Java-only: a Processor is Java code_

```java
public class DeepCopyOrder implements Processor {

    @Override
    public void process(Exchange exchange) {
        Order order = exchange.getMessage().getBody(Order.class);
        exchange.getMessage().setBody(new Order(order));
    }
}
```

### Aggregating

The `AggregationStrategy` is used for aggregating all the split exchanges together as a single response exchange, that becomes the outgoing exchange after the Split EIP block.

The example now aggregates with the `MyAggregationStrategy` class:

**Java**

```java
from("direct:a")
  .split(body(), new MyAggregationStrategy())
    .to("direct:b")
    .to("direct:c")
    .to("direct:d")
  .end()
  .to("mock:result");
```

**XML**

And in XML we can refer to the FQN class name with `#class:` syntax as shown below:

```xml
<route>
    <from uri="direct:a"/>
    <split aggregationStrategy="#class:com.foo.MyAggregationStrategy">
        <simple>${body}</simple>
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </split>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - split:
            aggregationStrategy: "#class:com.foo.MyAggregationStrategy"
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

> **Note**
> The Multicast, Recipient List, and Splitter EIPs have special support for using `AggregationStrategy` with access to the original input exchange. You may want to use this when you aggregate messages and there has been a failure in one of the messages, which you then want to enrich on the original input message and return as response; it’s the aggregate method with 3 exchange parameters.

### Split and aggregate example

This sample shows how you can split an Exchange, process each split message, aggregate and return a combined response to the original caller.

The route below illustrates this and how the split supports a custom `AggregationStrategy` to build up the combined response message.

**Java**

```java
// this routes starts from the direct:start endpoint
// the body is then split based on @ separator
// the splitter in Camel supports InOut as well, and for that we need
// to be able to aggregate what response we need to send back, so we provide our
// own strategy with the class MyOrderStrategy.
from("direct:start")
    .split(body().tokenize("@"), new MyOrderStrategy())
        // each split message is then send to this bean where we can process it
        .to("bean:MyOrderService?method=handleOrder")
        // this is important to end the splitter route as we do not want to do more routing
        // on each split message
    .end()
    // after we have split and handled each message, we want to send a single combined
    // response back to the original caller, so we let this bean build it for us,
    // this bean will receive the result of the aggregate strategy: MyOrderStrategy
    .to("bean:MyOrderService?method=buildCombinedResponse");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split aggregationStrategy="#class:com.foo.MyOrderStrategy">
        <tokenize token="@"/>
        <to uri="bean:MyOrderService?method=handleOrder"/>
    </split>
    <to uri="bean:MyOrderService?method=buildCombinedResponse"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            aggregationStrategy: "#class:com.foo.MyOrderStrategy"
            expression:
              tokenize:
                token: "@"
            steps:
              - to:
                  uri: bean:MyOrderService
                  parameters:
                    method: handleOrder
        - to:
            uri: bean:MyOrderService
            parameters:
              method: buildCombinedResponse
```

And the OrderService bean is as follows:

```java
public static class MyOrderService {

    private static int counter;

    /**
     * We just handle the order by returning an id line for the order
     */
    public String handleOrder(String line) {
        LOG.debug("HandleOrder: {}", line);
        return "(id=" + ++counter + ",item=" + line + ")";
    }

    /**
     * We use the same bean for building the combined response to send
     * back to the original caller
     */
    public String buildCombinedResponse(String line) {
        LOG.debug("BuildCombinedResponse: {}", line);
        return "Response[" + line + "]";
    }
}
```

And our custom `AggregationStrategy` that is responsible for holding the in progress aggregated message that after the splitter is ended will be sent to the `buildCombinedResponse` method for final processing before the combined response can be returned to the waiting caller.

```java
/**
 * This is our own order aggregation strategy where we can control
 * how each split message should be combined. As we do not want to
 * loos any message we copy from the new to the old to preserve the
 * order lines as we process them
 */
public static class MyOrderStrategy implements AggregationStrategy {

    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        // put order together in old exchange by adding the order from new exchange

        if (oldExchange == null) {
            // the first time we aggregate we only have the new exchange,
            // so we just return it
            return newExchange;
        }

        String orders = oldExchange.getIn().getBody(String.class);
        String newLine = newExchange.getIn().getBody(String.class);

        LOG.debug("Aggregate old orders: {}", orders);
        LOG.debug("Aggregate new order: {}", newLine);

        // put orders together separating by semicolon
        orders = orders + ";" + newLine;
        // put combined order back on old to preserve it
        oldExchange.getIn().setBody(orders);

        // return old as this is the one that has all the orders gathered until now
        return oldExchange;
    }
}
```

So let’s run the sample and see how it works.

We send an Exchange to the direct:start endpoint containing a message body with the String value: `A@B@C`. The flow is:

```text
HandleOrder: A
HandleOrder: B
Aggregate old orders: (id=1,item=A)
Aggregate new order: (id=2,item=B)
HandleOrder: C
Aggregate old orders: (id=1,item=A);(id=2,item=B)
Aggregate new order: (id=3,item=C)
BuildCombinedResponse: (id=1,item=A);(id=2,item=B);(id=3,item=C)
Response to caller: Response[(id=1,item=A);(id=2,item=B);(id=3,item=C)]
```

### Chunking with group

The `group` option on the Split EIP allows grouping N split items together into a single message with a `java.util.List` body. This is useful when you want to process items in batches rather than one at a time.

**Java**

```java
from("direct:start")
    .split(body()).group(3)
        .to("mock:batch");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split group="3">
        <simple>${body}</simple>
        <to uri="mock:batch"/>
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
            group: 3
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:batch
```

If the input has 7 items, the route above produces 3 exchanges: one with items 1-3, one with items 4-6, and one with item 7.

> **Note**
> This `group` option is on the Split EIP definition itself and works with any expression. It is different from the `group` option on the [Tokenize](../../4.22.x/languages/tokenize-language.md) language, which groups tokenized text lines together.

## See Also

-   [Splitting Big Messages](split-streaming.md)
    
-   [Splitting When Parts Fail](split-errors.md)
    
-   [Multicast](multicast-eip.md) and [Recipient List](recipientList-eip.md), which have many options in common with the Split EIP