# Enrich

Camel supports the [Content Enricher](http://www.enterpriseintegrationpatterns.com/DataEnricher.html) from the [EIP patterns](enterprise-integration-patterns.md).

![An enricher receives a basic message, gets the missing data from a resource, and sends on the enriched message](_images/eip/DataEnricher.gif)

In Camel the Content Enricher can be done in several ways:

-   Using [Enrich](#) EIP or [Poll Enrich](pollEnrich-eip.md) EIP
    
-   Using a [Message Translator](message-translator.md)
    
-   Using a [Processor](../../../manual/processor.md) with the enrichment programmed in Java
    
-   Using a [Bean](bean-eip.md) EIP with the enrichment programmed in Java
    

The most natural Camel approach is using [Enrich](#) EIP, which comes as two kinds:

-   [Enrich](#) EIP: This is the most common content enricher that uses a `Producer` to obtain the data. It is usually used for [Request Reply](requestReply-eip.md) messaging, for instance, to invoke an external web service.
    
-   [Poll Enrich](pollEnrich-eip.md) EIP: Uses a [Polling Consumer](polling-consumer.md) to obtain the additional data. It is usually used for [Event Message](event-message.md) messaging, for instance, to read a file or download one using [FTP](../ftp-component.md).
    

> **Note**
> This page documents the Enrich EIP.

The Enrich eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the endpoint URI to enrich from. |  | ExpressionDefinition |
| **variableSend** | To use a variable as the source for the message body to send. When using send variable then the message body is taken from this variable instead of the current message, however the headers from the message will still be used as well. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **aggregationStrategy** | Sets the AggregationStrategy to be used to merge the reply from the external service, into a single outgoing message. By default Camel will use the reply from the external service as outgoing message. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | This option can be used to explicitly declare the method name to use, when using POJOs as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If this option is false then the aggregate method is not used if there was no data to enrich. If this option is true then null values is used as the oldExchange (when no data to enrich), when using POJOs as the AggregationStrategy. |  | String |
| **aggregateOnException** | If this option is false then the aggregate method is not used if there was an exception thrown while trying to retrieve the data to enrich from the resource. Setting this option to true allows end users to control what to do if there was an exception in the aggregate method. | false | Boolean |
| **shareUnitOfWork** | Shares the UnitOfWork with the parent and the resource exchange. Enrich will by default not share unit of work between the parent exchange and the resource exchange. This means the resource exchange has its own individual unit of work. | false | Boolean |
| **cacheSize** | Sets the maximum size used by the ProducerCache which is used to cache and reuse producers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **ignoreInvalidEndpoint** | Whether to ignore an invalid endpoint URI when trying to create a producer with that endpoint. | false | Boolean |
| **allowOptimisedComponents** | Whether to allow components to optimise enricher if they are SendDynamicAware. | true | Boolean |
| **autoStartComponents** | Whether to auto startup components when enricher is starting up. | true | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Enrich EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what the producer of its endpoint sends | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what the producer of its endpoint leaves | The reply of the endpoint, with the default aggregation strategy. With variableReceive the reply goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    

Not known when `aggregationStrategy` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Enrich eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |

## Content enrichment using Enrich EIP

Enrich EIP is the most common content enricher that uses a `Producer` to obtain the data.

The content enricher (`enrich`) retrieves additional data from a _resource endpoint_ to enrich an incoming message (contained in the _original exchange_).

### Keeping the message: the reply in a variable

By default, the reply of the resource endpoint becomes the message, as with `to`: the reply body replaces the body. To keep the message as it is, set `variableReceive`: the reply body is stored in that variable, and the message body and headers stay unchanged. This is the simplest way to enrich, with no aggregation strategy to write.

For example, the body is an order that is sent to the stock service with request-reply, and the order stays the body, so it can be sent on after the stock service has answered:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jms:queue:orders")
  .enrich().constant("jms:queue:stock").variableReceive("stock")
  .log("Stock service answered for ${header.orderId}: ${variable.stock}")
  .to("jms:queue:reserved");
```

```xml
<route>
  <from uri="jms:queue:orders"/>
  <enrich variableReceive="stock">
    <constant>jms:queue:stock</constant>
  </enrich>
  <log message="Stock service answered for ${header.orderId}: ${variable.stock}"/>
  <to uri="jms:queue:reserved"/>
</route>
```

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - enrich:
            expression:
              constant: jms:queue:stock
            variableReceive: stock
        - log:
            message: "Stock service answered for ${header.orderId}: ${variable.stock}"
        - to:
            uri: jms:queue:reserved
```

The headers of the reply are stored as variables too, using the pattern `header:<variable>.<headerName>`, for example `header:stock.JMSCorrelationID`. To send something other than the message body to the resource endpoint, set `variableSend` to the name of a variable that holds the request body; the message body is then not sent at all.

`variableReceive` works the same with `to` when it uses request-reply (`exchangePattern: InOut`) and with [Poll Enrich](pollEnrich-eip.md). See [Variables](../../../manual/variables.md) for more about `variableSend` and `variableReceive`. When an aggregation strategy is set as well, the result of the strategy is stored in the variable.

### Merging the reply with an aggregation strategy

An `AggregationStrategy` is used to combine the original exchange and the _resource exchange_. The first parameter of the `AggregationStrategy.aggregate(Exchange, Exchange)` method corresponds to the original exchange, the second parameter the resource exchange.

Here’s an example for implementing an `AggregationStrategy`, which merges the two data as a `String` with colon separator:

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

In the example Camel will call the http endpoint to collect some data, that will then be merged with the original message using the `AggregationStrategy`:

-   Java
    
-   XML
    
-   YAML
    

```java
AggregationStrategy aggregationStrategy = ...

from("direct:start")
  .enrich("http:remoteserver/foo", aggregationStrategy)
  .to("mock:result");
```

```xml
  <route>
    <from uri="direct:start"/>
    <enrich aggregationStrategy="myStrategy">
      <constant>http:remoteserver/foo</constant>
    </enrich>
    <to uri="mock:result"/>
  </route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            expression:
              constant: http:remoteserver/foo
            aggregationStrategy: "#myStrategy"
        - to:
            uri: mock:result
- beans:
    - name: myStrategy
      type: com.foo.ExampleAggregationStrategy
```

### Aggregation Strategy is optional

The aggregation strategy is optional. If not provided, then Camel will just use the result exchange as the result: the reply replaces the message body. To keep the message, store the reply in a variable with `variableReceive`, as shown above.

The following example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .enrich("http:remoteserver/foo")
  .to("direct:result");
```

```xml
<route>
    <from uri="direct:start"/>
    <enrich>
        <constant>http:remoteserver/foo</constant>
    </enrich>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            expression:
              constant: http:remoteserver/foo
        - to:
            uri: mock:result
```

Would be the same as using `to`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("http:remoteserver/foo")
  .to("direct:result");
```

```xml
<route>
    <from uri="direct:start"/>
    <to uri="http:remoteserver/foo"/>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: http:remoteserver/foo
        - to:
            uri: mock:result
```

### Using dynamic uris

Both `enrich` and `pollEnrich` supports using dynamic uris computed based on information from the current Exchange. For example, to enrich from a HTTP endpoint where the header with key orderId is used as part of the content-path of the HTTP url:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .enrich().simple("http:myserver/${header.orderId}/order")
  .to("direct:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <enrich>
    <simple>http:myserver/${header.orderId}/order</simple>
  </enrich>
  <to uri="direct:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            expression:
              simple:
                expression: "http:myserver/${header.orderId}/order"
        - to:
            uri: mock:result
```

> **Tip**
> See the `cacheSize` option for more details on _how much cache_ to use depending on how many or few unique endpoints are used.

### Using out-of-the-box Aggregation Strategies

The `org.apache.camel.builder.AggregationStrategies` is a builder that can be used for creating commonly used aggregation strategies without having to create a class.

For example, the `ExampleAggregationStrategy` from previously can be built from a method of a POJO, which gets the body of the original exchange and the body of the resource exchange:

```java
public class MyMerger {

    public String merge(String original, String resource) {
        return original + ":" + resource;
    }
}

AggregationStrategy agg = AggregationStrategies.bean(MyMerger.class, "merge");
```

> **Note**
> Enrich calls only the `aggregate` method of the strategy, not `onCompletion`. A strategy that sets the message body in `onCompletion`, such as `AggregationStrategies.string(":")`, therefore leaves the body unchanged.

There are many other possibilities with the `AggregationStrategies` builder, and for more details see the [AggregationStrategies javadoc](https://www.javadoc.io/doc/org.apache.camel/camel-core-model/latest/org/apache/camel/builder/AggregationStrategies.html).

## See More

See [Poll Enrich](pollEnrich-eip.md) EIP