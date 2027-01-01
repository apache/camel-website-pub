# Recipient List

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends a copy of the message to each endpoint of a list. The list comes from an expression, so it can be another one for each message.

![A recipient list sends a copy of the message to A, B and D, and not to C](_images/eip/RecipientList.gif)

It is the [Recipient List](https://www.enterpriseintegrationpatterns.com/patterns/messaging/RecipientList.html) from the [EIP patterns](enterprise-integration-patterns.md). When the places are always the same, use [Multicast](multicast-eip.md). For a single endpoint with a value of the message in it, use [To D](toD-eip.md). For more, see [Which Router?](choice-eip.md#_which_router)

## Example

A method of a bean decides who gets an order:

_Java-only: a bean that returns the endpoints_

```java
@BindToRegistry("whoGetsIt")
public class WhoGetsIt {

    public List<String> endpoints(String order) {
        if (order.contains("urgent")) {
            return List.of("jms:queue:urgent", "direct:callDriver");
        }
        return List.of("jms:queue:normal");
    }
}
```

The route sends the order to each of them, one after the other:

**Java**

```java
from("direct:order")
    .recipientList().method("whoGetsIt", "endpoints")
    .log("The order is sent");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <recipientList>
    <method ref="whoGetsIt" method="endpoints"/>
  </recipientList>
  <log message="The order is sent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - recipientList:
            expression:
              method:
                ref: whoGetsIt
                method: endpoints
        - log:
            message: "The order is sent"
```

-   Each endpoint gets the message as it was before. It does not see what the others have done to it.
    
-   When the list is empty or `null`, nothing is sent, and the route goes on with the same message.
    

> **Warning**
> Do not take the endpoints from a message that comes from outside, such as a header of an HTTP request. The sender could then choose any endpoint, also a file or another system. Decide in your own code, as above.

## The List

The expression returns a collection, an array, an iterator, or a `String` with commas between the endpoints. Spaces around them do no harm. This one uses a property, with a semicolon as the `delimiter`:

```properties
order.receivers = jms:queue:orders; file:archive?fileExist=Append
```

**Java**

```java
from("direct:order")
    .recipientList(constant("{{order.receivers}}"), ";");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <recipientList delimiter=";">
    <constant>{{order.receivers}}</constant>
  </recipientList>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - recipientList:
            delimiter: ";"
            expression:
              constant:
                expression: "{{order.receivers}}"
```

Use another delimiter when an endpoint URI has a comma in it.

Camel keeps up to 1,000 endpoints in a cache. When your URIs are always different, set `cacheSize` to `-1` to turn it off.

## The Replies

The route goes on with the reply of the _last_ endpoint. To join all the replies, set an [aggregation strategy](aggregation-strategy.md):

**Java**

```java
from("direct:order")
    .recipientList(method("whoGetsIt", "endpoints"))
        .aggregationStrategy(new GroupedBodyAggregationStrategy())
    .end()
    .log("Replies: ${body}");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:order"/>
    <recipientList aggregationStrategy="toList">
      <method ref="whoGetsIt" method="endpoints"/>
    </recipientList>
    <log message="Replies: ${body}"/>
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
      uri: direct:order
      steps:
        - recipientList:
            aggregationStrategy: toList
            expression:
              method:
                ref: whoGetsIt
                method: endpoints
        - log:
            message: "Replies: ${body}"
```

To go on with the original message, use `UseOriginalAggregationStrategy`.

### Waiting for a JMS Reply

In a route that starts with a file or a timer, nobody waits for an answer, so JMS sends the message and does not wait either. To wait for a reply from one of the endpoints, add `exchangePattern=InOut` to its URI, such as `jms:queue:orders?exchangePattern=InOut`. This only changes this call, and not the rest of the route. See [Request Reply](requestReply-eip.md).

## When an Endpoint Fails

 
| Setting | What happens |
| --- | --- |
| The default | The other endpoints still get the message. At the end, the message fails with the last error. |
| `stopOnException` | The endpoints after the one that failed do not get the message. |
| `aggregationStrategy` | The strategy gets the errors and decides, see [As a Java Class](aggregation-strategy.md#_as_a_java_class) |
| `shareUnitOfWork` | An error of one endpoint makes the whole message fail, also when it went to a dead letter channel |

A URI that is not valid, such as one with a component that does not exist, is different. The message fails, and _none_ of the endpoints gets it. With `ignoreInvalidEndpoints`, Camel skips it, and the log says so only on the `DEBUG` level.

## At the Same Time

With `parallelProcessing`, up to 10 endpoints are called at the same time. With `timeout`, the route waits only this long for all of them together:

**Java**

```java
from("direct:quote")
    .recipientList(method("whoGetsIt", "endpoints"))
        .parallelProcessing().timeout(2000)
        .aggregationStrategy(new GroupedBodyAggregationStrategy())
    .end()
    .to("direct:bestQuote");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:quote"/>
    <recipientList parallelProcessing="true" timeout="2s"
                   aggregationStrategy="toList">
      <method ref="whoGetsIt" method="endpoints"/>
    </recipientList>
    <to uri="direct:bestQuote"/>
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
      uri: direct:quote
      steps:
        - recipientList:
            parallelProcessing: true
            timeout: 2s
            aggregationStrategy: toList
            expression:
              method:
                ref: whoGetsIt
                method: endpoints
        - to:
            uri: direct:bestQuote
```

-   After the timeout, the route goes on with the replies that are there. The calls that are too late can still go on in the background, so the other system may have done its work.
    
-   Without an aggregation strategy, the reply of the last endpoint _in the list_ goes on. With `streaming`, it is the one that came last.
    
-   For another number of threads, set `executorService` to a [thread pool or thread pool profile](../../../manual/threading-model.md).
    
-   The steps after the Recipient List run on a thread of the pool. To go on with the first thread, set `synchronous`.
    

## The Annotation

You can also put `@RecipientList` on the method. The bean then sends the message itself, and the route only calls the bean. The annotation has the same options:

_Java-only: a bean that is a recipient list_

```java
@BindToRegistry("sendOrder")
public class SendOrder {

    @RecipientList(parallelProcessing = true)
    public List<String> endpoints(String order) {
        return List.of("jms:queue:orders", "direct:audit");
    }
}
```

**Java**

```java
from("direct:order")
    .bean("sendOrder", "endpoints");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <bean ref="sendOrder" method="endpoints"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - bean:
            ref: sendOrder
            method: endpoints
```

> **Warning**
> Call such a method only with [Bean](bean-eip.md). From a Recipient List, the message is sent twice: first by the method, and then to what the reply says.

## Options

The Recipient List eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the list of recipient endpoint URIs. The result can be a comma-separated string, a Collection, or an Iterator of endpoint URIs. |  | ExpressionDefinition |
| **delimiter** | Delimiter used if the Expression returned multiple endpoints. Can be turned off using the value false. | , | String |
| **aggregationStrategy** | Sets the AggregationStrategy to be used to assemble the replies from the recipients, into a single outgoing message. By default Camel uses the last reply as the outgoing message. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | This option can be used to explicitly declare the method name to use, when using POJOs as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If this option is false then the aggregate method is not used if there was no data to enrich. If this option is true then null values is used as the oldExchange (when no data to enrich), when using POJOs as the AggregationStrategy. | false | Boolean |
| **parallelAggregate** | **Deprecated** If enabled then the aggregate method on AggregationStrategy can be called concurrently. Notice that this would require the implementation of AggregationStrategy to be implemented as thread-safe. By default this is false meaning that Camel synchronizes the call to the aggregate method. Though in some use-cases this can be used to achieve higher performance when the AggregationStrategy is implemented as thread-safe. | false | Boolean |
| **parallelProcessing** | If enabled then sending messages to the recipients occurs concurrently. Note the caller thread will still wait until all messages has been fully processed, before it continues. | false | Boolean |
| **synchronous** | Sets whether synchronous processing should be strictly used. When enabled then the same thread is used to continue routing after the recipient list is complete, even if parallel processing is enabled. | false | Boolean |
| **timeout** | Sets a total timeout specified in millis, when using parallel processing. If the Recipient List hasn’t been able to send and process all replies within the given timeframe, then the timeout triggers and the Recipient List breaks out and continues. Tasks that are still running when the timeout is reached may continue to run. | 0 | String |
| **executorService** | Refers to a custom Thread Pool to be used for parallel processing. Notice if you set this option, then parallel processing is automatically implied, and you do not have to enable that option as well. |  | ExecutorService |
| **stopOnException** | Stops further processing if an exception or failure occurred during processing of an exchange and the caused exception will be thrown. It also stops when the exception was handled by the error handler, such as by onException. | false | Boolean |
| **ignoreInvalidEndpoints** | Whether to ignore an invalid endpoint URI when trying to create a producer with that endpoint. | false | Boolean |
| **streaming** | If enabled then Camel will process replies out-of-order, eg in the order they come back. If disabled, Camel will process replies in the same order as defined by the recipient list. | false | Boolean |
| **onPrepare** | Uses the Processor when preparing the exchange to be sent. This can be used to deep-clone messages that should be sent, or any custom logic needed before the exchange is sent. |  | Processor |
| **cacheSize** | Sets the maximum size used by the ProducerCache which is used to cache and reuse producers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **shareUnitOfWork** | Shares the UnitOfWork with the parent and each of the sub messages. Recipient List will by default not share unit of work between the parent exchange and each recipient exchange. This means each sub exchange has its own individual unit of work. | false | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Recipient List EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | The reply of the last recipient, unless an aggregationStrategy is set. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Recipient List eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelRecipientListEndpoint** | The endpoint uri of this recipient list. |  | String |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |