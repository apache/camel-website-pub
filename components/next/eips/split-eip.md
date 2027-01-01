# Split

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Takes a message with many elements apart, such as an order with its items or a file with its lines, and runs the steps in it once for each element.

![A new order with three items goes through a splitter, and comes out as three messages with an order item each](_images/eip/Sequencer.gif)

It is the [Splitter](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Sequencer.html) from the [EIP patterns](enterprise-integration-patterns.md). Two more pages go with this one:

-   [Splitting Big Messages](split-streaming.md): big files with little memory, and going on where the last run stopped
    
-   [Splitting When Parts Fail](split-errors.md): how to stop, to tolerate some errors, or to treat the message as a whole
    

## Example

The body is an order in JSON. Each item goes to `direct:item`. When all of them are done, the order goes to `direct:done`:

**Java**

```java
from("direct:order")
    .split().jq(".items[]")
        .to("direct:item")
    .end()
    .to("direct:done");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <split>
    <jq>.items[]</jq>
    <to uri="direct:item"/>
  </split>
  <to uri="direct:done"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - split:
            expression:
              jq:
                expression: ".items[]"
            steps:
              - to:
                  uri: direct:item
        - to:
            uri: direct:done
```

```json
{"id": 7, "items": [{"sku": "pen"}, {"sku": "book"}]}
```

The route above, drawn by Camel:

![Diagram: from direct:order to a split of the items, with direct:item in it, and then to direct:done](_images/eip/route-split.png)

-   `direct:item` is called for `{"sku":"pen"}`, and then for `{"sku":"book"}`, one after the other.
    
-   `direct:done` gets the order as it was before the Split. To get the results of the parts instead, see [Joining the Results](#_aggregating).
    
-   In Java, `end()` is the end of the Split. Without it, `direct:done` would be called for each item.
    

## How to Split What

 
| You have | Split with |
| --- | --- |
| A list, an array, or another Java collection | The body itself: `split(body())` in Java, or the [Simple](../languages/simple-language.md) expression `${body}` |
| Lines of text | [Tokenize](../languages/tokenize-language.md) with the token `\n` |
| JSON | [jq](../languages/jq-language.md), such as `.items[]`, or [JSONPath](../languages/jsonpath-language.md) |
| XML | [XPath](../languages/xpath-language.md), such as `//item`, or [XML Tokenize](../languages/xtokenize-language.md) for big files |
| CSV and other formats with records | [Unmarshal](unmarshal-eip.md) first, and then the body |
| A Zip or Tar file | The body, after [unmarshal](unmarshal-eip.md) with the [Zip File](../dataformats/zipFile-dataformat.md) data format |
| Something else | A method of a [bean](../languages/bean-language.md) that returns a list or an iterator |

When you split the body, its type decides what a part is:

 
| Type | Parts |
| --- | --- |
| `Collection`, `Iterable`, `Iterator`, array | Each element |
| `Map` | Each entry. This is also so for a JSON object that you have unmarshalled. |
| `String` | Split at each comma, see [Splitting With a Delimiter](#_splitting_with_a_delimiter) |
| Any other type | One part, with the whole body |

### Splitting With a Delimiter

A `String` is split at each comma. For another character, set `delimiter`. This route splits text such as `pen;book;ink`:

**Java**

```java
from("direct:names")
    .split(body()).delimiter(";")
        .to("direct:name")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:names"/>
  <split delimiter=";">
    <simple>${body}</simple>
    <to uri="direct:name"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:names
      steps:
        - split:
            delimiter: ";"
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:name
```

With the delimiter `single`, nothing is split, whatever the type is: there is one part with the whole body.

### XPath in the Split

When you split with XPath, each part is a document of its own. So start the paths in the Split at its root element. `@sku` finds nothing, with no error, and `/*/@sku` is right:

**Java**

```java
Namespaces ns = new Namespaces("s", "urn:acme:stock");

from("direct:stock")
    .split(xpath("//s:item", ns))
        // not @sku or s:available: they start above the item element
        .setVariable("sku", xpath("/*/@sku", String.class, ns))
        .setVariable("available", xpath("/s:item/s:available", String.class, ns))
        .to("direct:item");
```

**XML**

```xml
<camel xmlns:s="urn:acme:stock">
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
      <to uri="direct:item"/>
    </split>
  </route>
</camel>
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
                  uri: direct:item
```

See [XPath inside a Split](../languages/xpath-language.md#_xpath_inside_a_split) for more.

## Many Elements in One Part

It is often faster to process 100 rows at once than one at a time. With `group`, each part is a list with that many elements:

**Java**

```java
from("direct:rows")
    .split(body()).group(100)
        .to("direct:insertRows")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:rows"/>
  <split group="100">
    <simple>${body}</simple>
    <to uri="direct:insertRows"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:rows
      steps:
        - split:
            group: 100
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:insertRows
```

With 250 rows, there are three parts: with 100, 100 and 50 rows.

The [Tokenize](../languages/tokenize-language.md) language has its own `group` option. It joins lines to one text, and not to a list. See [Splitting files by grouping N lines together](split-streaming.md#_splitting_files_by_grouping_n_lines_together).

## Joining the Results

After the Split, the route goes on with the original message. What the steps did to the parts is gone. To go on with the results, set an [aggregation strategy](aggregation-strategy.md), which says how to join them. This route asks for the price of each item, and returns a list with all the prices:

**Java**

```java
from("direct:prices")
    .split(body(), new GroupedBodyAggregationStrategy())
        .to("http:shop.acme.com/price")
        .convertBodyTo(String.class)
    .end()
    .log("All prices: ${body}");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:prices"/>
    <split aggregationStrategy="toList">
      <simple>${body}</simple>
      <to uri="http:shop.acme.com/price"/>
      <convertBodyTo type="String"/>
    </split>
    <log message="All prices: ${body}"/>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: toList
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: direct:prices
      steps:
        - split:
            aggregationStrategy: toList
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: http:shop.acme.com/price
              - convertBodyTo:
                  type: String
        - log:
            message: "All prices: ${body}"
```

The results are in the order of the parts, also with `parallelProcessing`. With `streaming` as well, they are in the order in which they were ready.

> **Note**
> An [Aggregate](aggregate-eip.md) EIP _in_ the Split does not change what comes out of the Split. It works on its own, and sends its groups only to its own steps.

## At the Same Time

By default, one part runs after the other. With `parallelProcessing`, up to 10 run at the same time:

**Java**

```java
from("direct:order")
    .split().jq(".items[]").parallelProcessing()
        .to("direct:item")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <split parallelProcessing="true">
    <jq>.items[]</jq>
    <to uri="direct:item"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - split:
            parallelProcessing: true
            expression:
              jq:
                expression: ".items[]"
            steps:
              - to:
                  uri: direct:item
```

-   The route still waits until all the parts are done.
    
-   For another number of threads, set `executorService` to a [thread pool or thread pool profile](../../../manual/threading-model.md).
    
-   The parts do not take part in the transaction of the route, as this belongs to one thread.
    
-   The steps after the Split run on a thread of the pool. To go on with the first thread, set `synchronous`.
    
-   The results are joined one at a time. So do the slow work in the steps, and not in the aggregation strategy.
    

## First, Last, and How Many

Each part has these exchange properties:

 
| Property | Value |
| --- | --- |
| `CamelSplitIndex` | The number of the part, from 0 |
| `CamelSplitComplete` | `true` for the last part |
| `CamelSplitSize` | How many parts there are. With `streaming`, only the last part has it. |

This route logs the number of lines at the end of each file:

**Java**

```java
from("file:inbox")
    .split(body().tokenize("\n")).streaming()
        .to("direct:line")
        .filter(exchangeProperty(Exchange.SPLIT_COMPLETE))
            .log("${file:name}: ${exchangeProperty.CamelSplitSize} lines")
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
            <log message="${file:name}: ${exchangeProperty.CamelSplitSize} lines"/>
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
                        message: "${file:name}: ${exchangeProperty.CamelSplitSize} lines"
```

## What the Parts Share

Each part has its own copy of the headers, exchange properties and variables. So a part can set a header, and the other parts and the original message do not see it.

But Camel does not copy the _objects_ in them. A list in an exchange property is the same list for all parts, and also after the Split. The same is true for the elements: when a part changes its `Order` object, the original message has the changed one too.

-   This is a simple way to collect something. With `parallelProcessing`, the object must be safe for many threads.
    
-   To avoid it, set `onPrepare` to a processor that copies the object. Camel calls it for each part first:
    

_Java-only: a processor that copies the order_

```java
@BindToRegistry("copyOrder")
public class CopyOrder implements Processor {

    @Override
    public void process(Exchange exchange) {
        Order order = exchange.getMessage().getBody(Order.class);
        exchange.getMessage().setBody(new Order(order));
    }
}
```

**Java**

```java
from("direct:orders")
    .split(body()).onPrepare("copyOrder")
        .to("direct:changeOrder")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <split onPrepare="copyOrder">
    <simple>${body}</simple>
    <to uri="direct:changeOrder"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - split:
            onPrepare: copyOrder
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:changeOrder
```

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

## See Also

-   [Splitting Big Messages](split-streaming.md)
    
-   [Splitting When Parts Fail](split-errors.md)
    
-   [Aggregation Strategies](aggregation-strategy.md)
    
-   [Composed Message Processor](composed-message-processor.md), to send each part to another service
    
-   [Multicast](multicast-eip.md), to send the same message to many places