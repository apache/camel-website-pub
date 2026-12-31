# Wire Tap

A Wire Tap sends a copy of the message to another place, and the route goes on without waiting for it. Use it for work that must not slow down the route, such as an audit log, statistics or a test system. It is the [Wire Tap](https://www.enterpriseintegrationpatterns.com/patterns/messaging/WireTap.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A message goes from the source to the destination, and the wire tap between them sends a copy to another channel](_images/eip/WireTap.gif)

## Example

The tapped route waits for a second. So `log:result` is before `log:tap` in the log:

**Java**

```java
from("direct:start")
    .to("log:foo")
    .wireTap("direct:tap")
    .to("log:result");

from("direct:tap")
    .delay(1000)
    .setBody(constant("Tapped"))
    .to("log:tap");
```

**XML**

```xml
<camel>

  <route>
    <from uri="direct:start"/>
    <to uri="log:foo"/>
    <wireTap uri="direct:tap"/>
    <to uri="log:result"/>
  </route>

  <route>
    <from uri="direct:tap"/>
    <delay>
      <constant>1000</constant>
    </delay>
    <setBody>
      <constant>Tapped</constant>
    </setBody>
    <to uri="log:tap"/>
  </route>

</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: log:foo
        - wireTap:
            uri: direct:tap
        - to:
            uri: log:result
- route:
    from:
      uri: direct:tap
      steps:
        - delay:
            expression:
              constant:
                expression: "1000"
        - setBody:
            expression:
              constant:
                expression: Tapped
        - to:
            uri: log:tap
```

## What the Tap Does

 
|  | How it works |
| --- | --- |
| The message | The tap gets a copy of the exchange, with the same body, headers, exchange properties and variables. When it changes a header or sets a new body, the route does not see it. |
| The reply | None. The exchange pattern is `InOnly`, and the result of the tap is dropped. |
| Errors | An error in the tap does not stop the route. When the tap is a `direct:` route, the error handler of that route handles it. |
| Transactions | The tap runs on another thread, so it is not part of the transaction of the route. |
| Shutdown | Camel waits for the taps that still run or wait, up to the [shutdown timeout](../../../manual/graceful-shutdown.md). |
> **Note**
> The messages of the tap are only in memory. When they must not get lost, send them to a queue in the route itself, with a [Multicast](multicast-eip.md) or a second [To](to-eip.md).

## A Destination That Depends on the Message

The URI can have [Simple](../languages/simple-language.md) expressions, as in [To D](toD-eip.md). Here, the header `id` is part of the name of the queue:

**Java**

```java
from("direct:start")
    .wireTap("jms:queue:backup-${header.id}")
    .to("bean:doSomething");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <wireTap uri="jms:queue:backup-${header.id}"/>
  <to uri="bean:doSomething"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - wireTap:
            uri: "jms:queue:backup-${header.id}"
        - to:
            uri: bean:doSomething
```

## When the Body Can Change

The exchange is copied, but not the object in the body. When the body is a `Map`, a list or an object of your own, the route and the tap have the same one. When the tap changes it, the route sees the change, and the other way round.

To prevent this, make a copy of the body in `onPrepare`:

**Java**

```java
from("direct:start")
    .wireTap("direct:tap").onPrepare(new CopyMap()).end()
    .to("bean:doSomething");
```

**XML**

```xml
<camel>
    <bean name="copyMap" type="com.acme.CopyMap"/>

    <route>
        <from uri="direct:start"/>
        <wireTap uri="direct:tap" onPrepare="#copyMap"/>
        <to uri="bean:doSomething"/>
    </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: copyMap
      type: com.acme.CopyMap

- route:
    from:
      uri: direct:start
      steps:
        - wireTap:
            uri: direct:tap
            onPrepare: "#copyMap"
        - to:
            uri: bean:doSomething
```

_Java-only: a Processor that copies the body_

```java
public class CopyMap implements Processor {
    @Override
    public void process(Exchange exchange) {
        Map<?, ?> body = exchange.getMessage().getBody(Map.class);
        exchange.getMessage().setBody(new HashMap<>(body));
    }
}
```

Text, numbers and other objects that cannot change need no copy.

## The Thread Pool

The taps run on a thread pool, by default with the settings of the [default profile](../../../manual/threading-model.md): 10 threads, up to 20, and 1000 messages that wait. When all of this is full, the tap runs on the thread of the route, which then waits for it.

So when the destination is slow and there are many messages, give the Wire Tap a pool of its own, with a larger queue or with another policy for the messages that do not fit in:

**Java**

```java
from("direct:start")
    .wireTap("direct:tap").executorService("tapPool").end()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <wireTap uri="direct:tap" executorService="#tapPool"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - wireTap:
            uri: direct:tap
            executorService: "#tapPool"
        - to:
            uri: mock:result
```

> **Warning**
> When the pool is full, a route that was called with a `ProducerTemplate` from inside another route can hang ([CAMEL-29072](https://issues.apache.org/jira/browse/CAMEL-29072)). Set the rejected policy of the pool to `Abort` to prevent this: the tap then fails with a `RejectedExecutionException`, that the error handler of the route handles.

## Streams

A body that is a stream can be read only once. With [Stream caching](../../../manual/stream-caching.md), which is on by default, both the tap and the route can read it.

## Options

The Wire Tap eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **copy** | Whether to use a copy of the original exchange. | true | Boolean |
| **dynamicUri** | Whether the uri is dynamic or static. If dynamic then the simple language is used to evaluate a dynamic uri to use as the wire-tap destination, for each incoming message. | true | Boolean |
| **onPrepare** | Uses a processor when preparing the exchange to be sent. This can be used to deep-clone messages, or any custom logic needed before the exchange is sent. |  | Processor |
| **executorService** | Uses a custom thread pool for sending tapped exchanges. |  | ExecutorService |
| **uri** | **Required** The uri of the endpoint to send to. The uri can be dynamic computed using the simple language. |  | String |
| **variableSend** | To use a variable as the source for the message body to send. This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The headers of the current message are still used. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **cacheSize** | Sets the maximum size used by the ProducerCache which is used to cache and reuse producers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **ignoreInvalidEndpoint** | Whether to ignore invalid endpoint URIs and skip sending the message. | false | Boolean |
| **allowOptimisedComponents** | Whether to allow components to optimise toD if they are SendDynamicAware. | true | Boolean |
| **autoStartComponents** | Whether to auto startup components when toD is starting up. | true | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Wire Tap EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what the producer of its endpoint sends | 
The copy of the message goes to the producer of the endpoint. With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | `unchanged` | Sends a copy of the message to the endpoint: the body of the route stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Wire Tap eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |