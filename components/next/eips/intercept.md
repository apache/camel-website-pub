# Intercept

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run some steps for many routes, without changing these routes: write every incoming message to the log, count the steps, or send test messages to another place. An interceptor does this at the start of a route, before each step, or before each send.

## Which One to Use

  
| Interceptor | Runs | Use it to |
| --- | --- | --- |
| [`interceptFrom`](#Intercept-InterceptFrom) | Once, when a route gets a message | Log, check or reject what comes in |
| [`intercept`](#Intercept-Intercept) | Before each step of a route | Trace a message through the route |
| [`interceptSendToEndpoint`](#Intercept-InterceptSendToEndpoint) | Before a message is sent to an endpoint | Change or skip what goes out, such as in a test |

## When a Message Comes In

`interceptFrom` runs once for each message that a route gets:

**Java**

```java
interceptFrom()
    .log("Received: ${body}");

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <interceptFrom>
      <log message="Received: ${body}"/>
    </interceptFrom>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- interceptFrom:
    steps:
      - log:
          message: "Received: ${body}"
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

To intercept only some routes, give a [pattern](#_intercepting_endpoints_using_pattern_matching) for the URI in `from`:

-   `interceptFrom("jms*")` in Java
    
-   `<interceptFrom uri="jms*">` in XML
    
-   `uri: "jms*"` below `interceptFrom` in YAML
    

It is for routes only. It does not run for a `@Consume` method or for a consumer that you create in Java (see [POJO Consuming](../../../manual/pojo-consuming.md)).

In a route with a transaction, it runs before the transaction starts. See [Transaction boundaries](transactional-client.md#_transaction_boundaries).

## Before Each Step

`intercept` runs before each step of a route. The property `CamelInterceptedNodeId` has the id of the step:

**Java**

```java
intercept()
    .log("Next step: ${exchangeProperty.CamelInterceptedNodeId}");

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <intercept>
      <log message="Next step: ${exchangeProperty.CamelInterceptedNodeId}"/>
    </intercept>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- intercept:
    steps:
      - log:
          message: "Next step: ${exchangeProperty.CamelInterceptedNodeId}"
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

The route has two steps, so each message writes two lines:

```text
Next step: setHeader1
Next step: to1
```

### Which Steps

 
| Intercepted | Not intercepted |
| --- | --- |
| The steps of the route | The steps of [onException](../../../manual/exception-clause.md) |
| The steps inside another EIP, such as [Choice](choice-eip.md) or [Split](split-eip.md) | [onCompletion](../../../manual/oncompletion.md) and its steps |
| The steps inside `doTry`, `doCatch` and `doFinally` | `doTry`, `doCatch` and `doFinally` themselves |
|  | The steps of other interceptors |

### Only Some Steps

Use `onWhen` with the id of the step. A step has the id that you give it with `id`. Without one, Camel makes it from the name of the EIP, such as `setHeader1`. This runs only before the `to` steps:

**Java**

```java
intercept()
    .onWhen(simple("${exchangeProperty.CamelInterceptedNodeId} startsWith 'to'"))
    .log("Before a to: ${body}");

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <intercept>
      <onWhen>
        <simple>${exchangeProperty.CamelInterceptedNodeId} startsWith 'to'</simple>
      </onWhen>
      <log message="Before a to: ${body}"/>
    </intercept>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- intercept:
    onWhen:
      expression:
        simple:
          expression: "${exchangeProperty.CamelInterceptedNodeId} startsWith 'to'"
    steps:
      - log:
          message: "Before a to: ${body}"
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

### The Order of Several Intercepts

Before each step, they run in this order:

1.  Those of the [route configuration](../../../manual/route-configuration.md). The last one that is declared runs first.
    
2.  Those of the `RouteBuilder` or the YAML file, in the order in which they are declared.
    

## Before a Message Is Sent

`interceptSendToEndpoint` runs before a message is sent to an endpoint that matches the pattern. With `afterUri`, the message goes to one more endpoint when the send is done, such as a `direct` endpoint or a bean:

**Java**

```java
interceptSendToEndpoint("kafka*")
    .log("Before Kafka: ${body}")
    .afterUri("log:after-kafka");

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <interceptSendToEndpoint uri="kafka*" afterUri="log:after-kafka">
      <log message="Before Kafka: ${body}"/>
    </interceptSendToEndpoint>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- interceptSendToEndpoint:
    uri: "kafka*"
    afterUri: log:after-kafka
    steps:
      - log:
          message: "Before Kafka: ${body}"
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

-   It also works for an endpoint that is known only at runtime, such as with [To D](toD-eip.md).
    
-   It also runs for a send in [onException](../../../manual/exception-clause.md), such as to a dead letter queue.
    
-   It does not run for the sends of its own steps. Another `interceptSendToEndpoint` that matches does.
    
-   `CamelInterceptedNodeId` is the id of the interceptor here, and not that of the step.
    

### Do Not Send It

With `skipSendToOriginalEndpoint`, the message is not sent to the endpoint. Here, this is only for test messages. Without the `onWhen`, no message goes to Kafka:

**Java**

```java
interceptSendToEndpoint("kafka*").skipSendToOriginalEndpoint()
    .onWhen(simple("${header.biztype} == 'TEST'"))
    .log("Not sent to Kafka: ${body}");

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <interceptSendToEndpoint uri="kafka*" skipSendToOriginalEndpoint="true">
      <onWhen>
        <simple>${header.biztype} == 'TEST'</simple>
      </onWhen>
      <log message="Not sent to Kafka: ${body}"/>
    </interceptSendToEndpoint>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- interceptSendToEndpoint:
    uri: "kafka*"
    skipSendToOriginalEndpoint: true
    onWhen:
      expression:
        simple:
          expression: "${header.biztype} == 'TEST'"
    steps:
      - log:
          message: "Not sent to Kafka: ${body}"
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

When the `onWhen` does not match, the message goes to Kafka, and not to the `afterUri`, if there is one.

> **Tip**
> In a unit test, [Advice With](../../../manual/advice-with.md) can replace an endpoint with a mock in one line.

## Only Some Messages, and Stop

All three can have a [predicate](../../../manual/predicate.md) in `onWhen`, and then run only for the messages that match. [Stop](stop-eip.md) ends the message without an error, and no other step of the route runs:

**Java**

```java
interceptFrom()
    .onWhen(simple("${body} == null"))
    .log("Empty message, ignored")
    .stop();

from("direct:orders")
    .setHeader("status", constant("checked"))
    .to("kafka:orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <interceptFrom>
      <onWhen>
        <simple>${body} == null</simple>
      </onWhen>
      <log message="Empty message, ignored"/>
      <stop/>
    </interceptFrom>
  </routeConfiguration>

  <route>
    <from uri="direct:orders"/>
    <setHeader name="status">
      <constant>checked</constant>
    </setHeader>
    <to uri="kafka:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- interceptFrom:
    onWhen:
      expression:
        simple:
          expression: "${body} == null"
    steps:
      - log:
          message: "Empty message, ignored"
      - stop: {}
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: checked
        - to:
            uri: kafka:orders
```

## Patterns for the URI

`interceptFrom` and `interceptSendToEndpoint` take a pattern. Camel tries these in order:

  
| Pattern | Example | Matches |
| --- | --- | --- |
| The URI | `jms:queue:orders` | This endpoint. The options must be the same too, in any order. |
| A `*` at the end | `file:*` `file:order/inbox/*` | All URIs that start with the text before the `*` |
| A regular expression | `jms:queue:(gold|silver)` | All URIs that match as a whole |
> **Note**
> The options are part of the URI. So `jms:queue:orders` does not match `jms:queue:orders?concurrentConsumers=5`. Use `jms:queue:orders*` instead.

## Which Routes Are Intercepted

 
| Declared in | Applies to |
| --- | --- |
| A Java `RouteBuilder` | The routes of this class |
| A YAML file | The routes of this file |
| A `routeConfiguration` without an id | All routes of the application that do not choose a route configuration themselves |
| A `routeConfiguration` with an id | The routes that choose it |
| `<camelContext>` in classic Spring XML | The routes of this `<camelContext>` |

An XML file with `<camel>` or `<routes>` can have interceptors only in a `<routeConfiguration>`, as in the examples on this page. See [Route Configuration](../../../manual/route-configuration.md).

To intercept all routes in Java, use a `RouteConfigurationBuilder`:

_Java-only: an interceptor for all routes_

```java
public class MyInterceptors extends RouteConfigurationBuilder {

    @Override
    public void configuration() {
        routeConfiguration()
            .interceptFrom()
                .log("Received: ${body}");
    }
}
```

### interceptSendToEndpoint Reaches Further

> **Warning**
> An `interceptSendToEndpoint` also runs for all others that send to a matching endpoint: routes of other classes and files, and a `ProducerTemplate`. Only a route that has its own one for this endpoint uses that instead.

So give a pattern that matches only what you mean, and check the route with `onWhen` if you need to: `${routeId} == 'orders'`.

-   It is active as long as the route that declares it runs. When several routes declare one, the first is used for the others.
    
-   When the endpoint has an interceptor of its own, such as with `mockEndpoints` in a test, that one runs last.
    

## Exchange Properties

 
| Property | Value |
| --- | --- |
| `CamelInterceptedRouteId` | The id of the route |
| `CamelInterceptedNodeId` | With `intercept`, the id of the next step. Not set by `interceptFrom`. |
| `CamelInterceptedParentEndpointUri` | The URI in the `from` of the route |
| `CamelInterceptedEndpoint` | With `interceptSendToEndpoint`, the URI that the message is sent to. With `interceptFrom`, the URI where the message came into Camel: when a `timer` route calls a `direct` route, it is the `timer` in both. Not set by `intercept`. |

Read them with [Simple](../languages/simple-language.md), such as `${exchangeProperty.CamelInterceptedRouteId}`. In Java, the names are constants of `Exchange`, such as `Exchange.INTERCEPTED_ROUTE_ID`.