# ProducerTemplate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With a `ProducerTemplate`, your Java code sends a message to any Camel [endpoint](endpoint.md), such as a queue, or calls a route and gets its answer.

## Example

_Java-only: a class that calls Camel_

```java
@BindToRegistry("shop")
public class Shop {

    @Produce
    ProducerTemplate template;

    public void order(Order order) {
        // send it, and do not wait for an answer
        template.sendBody("jms:queue:orders", order);
    }

    public String price(String product) {
        // call a route, and get its answer as text
        return template.requestBody("direct:price", product, String.class);
    }
}
```

Camel sets the field when the class is a bean that Camel knows. See [Sending Messages from a Java Class](pojo-producing.md). In other code, call `context.createProducerTemplate()`.

## Use One Template

Create the template once, when the application starts, and use it for all messages and from all threads. Do not create one for each message in a processor: each has its own cache and its own threads.

When you created it yourself and do not need it any more, call `stop()`.

## Which Method

The first part of the name says if you want an answer:

 
| Method | What it does |
| --- | --- |
| `sendBody` | Sends a body, with no answer ([`InOnly`](exchange-pattern.md)) |
| `requestBody` | Sends a body, and returns the body of the answer (`InOut`) |
| `sendBodyAndHeader`, `requestBodyAndHeader`, `...AndHeaders` | The same, with headers |
| `sendBodyAndProperty`, `...AndProperties` | The same, with exchange properties |
| `send`, `request` | Take a `Processor` that fills the message, and return the whole `Exchange`, also with the headers of the answer |
| `asyncSendBody`, `asyncRequestBody`, and more | Return a `CompletableFuture` at once, see [Without Waiting](#_asynchronous_send_and_request) |

-   `sendBody` waits until the call is done. For a queue, this is when the message is on the queue. For a `direct` endpoint, this is when the route is done.
    
-   When you do not say the endpoint, it goes to the default one. Set it with `@Produce("jms:queue:orders")` or `setDefaultEndpointUri`.
    

## Calling a Route

To call a route and get its answer, let it start with [Direct](../components/4.22.x/direct-component.md):

**Java**

```java
from("direct:price")
    .to("bean:priceService");
```

**XML**

```xml
<route>
    <from uri="direct:price"/>
    <to uri="bean:priceService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - to:
            uri: bean:priceService
```

`requestBody("direct:price", "pen", String.class)` runs the route in your thread, and returns the body that is there at its end.

> **Important**
> A template does not call the route when the endpoint is something else, such as `file:inbox`. It writes a file into this folder. The route that reads the folder finds the file later, in its own thread, and you do not get its answer.

## Many Headers, and More

With a `FluentProducerTemplate` you write the message in small steps. This is easier to read when there is more than one header, and it can set variables too:

_Java-only: a message in small steps_

```java
FluentProducerTemplate fluent = context.createFluentProducerTemplate();

String price = fluent
    .to("direct:price")
    .withBody("pen")
    .withHeader("currency", "EUR")
    .withHeader("country", "DK")
    .withVariable("source", "web")
    .request(String.class);
```

Use `send()` in place of `request(...)` when you do not want an answer. `withProcessor` takes a [Processor](processor.md) that fills the message. Each call starts with an empty message, so you can use the same template again.

## When It Fails

It depends on what the method returns:

 
| Methods | What happens |
| --- | --- |
| `sendBody`, `requestBody`, and the others that return a body or nothing | They throw a `CamelExecutionException`. `getCause()` has the exception of the route. |
| `send` and `request`, which return an `Exchange` | They do not throw. Look at `exchange.getException()` yourself. |
| `asyncRequestBody` and others with a future | `get()` throws an `ExecutionException`, with the `CamelExecutionException` as its cause |

_Java-only: finding out what went wrong_

```java
try {
    template.requestBody("direct:price", "pen");
} catch (CamelExecutionException e) {
    // look for it in all the causes, as an EIP can wrap it in another one
    PriceException cause = ObjectHelper.getException(PriceException.class, e);
}
```

When the route handles the exception itself, with [`onException`](exception-clause.md) and `handled`, nothing fails for you. You get the body that the route made then.

## Without Waiting

The methods that start with `async` return at once, and send the message in another thread:

_Java-only: two calls at the same time_

```java
CompletableFuture<Object> pen = template.asyncRequestBody("direct:price", "pen");
CompletableFuture<Object> book = template.asyncRequestBody("direct:price", "book");

// wait 2 seconds at most, or get a TimeoutException
String price = template.extractFutureBody(pen, 2, TimeUnit.SECONDS, String.class);
```

The threads come from a pool that the template creates at the first such call. It has 10 threads. When they are all busy, 1,000 calls can wait. After that there are up to 20 threads, and then your own thread does the work. See [Threading Model](threading-model.md).

For another pool, call `setExecutorService` before the first call. The template also shuts down this pool when it is stopped.

## The Cache

A template keeps up to 1,000 producers, so it does not have to create one for each message. To change this for all templates:

```properties
camel.main.producerTemplateCacheSize = 50
```

For a single one, call `setMaximumCacheSize` before you use it. A `FluentProducerTemplate` has `withTemplateCustomizer` for this, which gives you the template in it.

## See Also

-   [ConsumerTemplate](consumertemplate.md), to get a message from an endpoint
    
-   [Sending Messages from a Java Class](pojo-producing.md)
    
-   [Testing](testing.md), where a test has a template already