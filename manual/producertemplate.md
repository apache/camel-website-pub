# ProducerTemplate

The `ProducerTemplate` interface allows you to send message exchanges to endpoints in a variety of different ways to make it easy to work with Camel [Endpoint](endpoint.md) instances from Java code.

It can be configured with a default endpoint if you just want to send lots of messages to the same endpoint; or you can specify an [Endpoint](endpoint.md) or uri as the first parameter.

> **Important**
> You are not meant to create a `ProducerTemplate` for each message invocation; you are meant to create a single instance on startup and keep it around. Also when you have finished using the `ProducerTemplate` you should call the `stop()` method to close down all the resources it has been using.

The `sendBody()` method allows you to send any object to an endpoint easily as shown:

_Java-only: sending messages using ProducerTemplate_

```java
// create the template once, such as on startup
ProducerTemplate template = context.createProducerTemplate();

// send to default endpoint
template.sendBody("<hello>world!</hello>");

// send to a specific queue
template.sendBody("activemq:MyQueue", "<hello>world!</hello>");

// send with a body and header
template.sendBodyAndHeader("activemq:MyQueue",
   "<hello>world!</hello>",
   "CustomerRating", "Gold");
```

You can also supply an `Exchange` or a `Processor` to customize the exchange.

## Send vs Request methods

The `ProducerTemplate` supports [Message Exchange Patterns](exchange-pattern.md) (MEP) that are used to control the messaging style to use:

-   _send methods_ - [Event Message](../components/next/eips/requestReply-eip.md#_event_message) (InOnly)
    
-   _request methods_ - [Request Reply](../components/4.22.x/eips/requestReply-eip.md) (InOut)
    

In other words, all the methods on the `ProducerTemplate` that starts with `sendXXX` are for InOnly messaging, and all the methods starting with `requestXXX` are for InOut messaging.

Let’s see an example where we invoke an endpoint to get the response (InOut):

_Java-only: using requestBody for request-reply messaging_

```java
Object response = template.requestBody("<hello/>");

// you can type convert the response to what you want such as String
String ret = template.requestBody("<hello/>", String.class);

// or specify the endpoint uri in the method
String reply = template.requestBody("cxf:bean:HelloWorldService", "<hello/>", String.class);
```

## Calling a route from Java code

To call a route from Java code and get its reply, let the route start with a [Direct](../components/4.22.x/direct-component.md) endpoint, and call it with `requestBody`. The route runs in the calling thread, and `requestBody` returns the message body as the route leaves it:

```java
from("direct:processOrder")
    .to("bean:orderService");
```

```java
String reply = template.requestBody("direct:processOrder", order, String.class);
```

Sending to the input endpoint of a route, such as `file:inbox` of a route that starts with `from("file:inbox")`, does not call that route. The template only runs the producer of that endpoint: it writes a file into the `inbox` directory, or with `jms:queue:orders` it sends a message to the queue. The route picks up that file or message later, in its own thread, and the template does not get the reply of the route.

To call a route without a body, or with exchange properties or variables, use the `FluentProducerTemplate`:

```java
Order order = FluentProducerTemplate.on(context)
    .withExchangeProperty("orderId", 123)
    .withVariable("source", "web")
    .to("direct:loadOrder")
    .request(Order.class);
```

The `ProducerTemplate` also has methods such as `sendBodyAndProperty` to send with an exchange property.

## Asynchronous send and request

The `asyncSend…​` and `asyncRequest…​` methods return a `CompletableFuture`, and send the message on a thread of a thread pool of the template. The template creates this pool at the first asynchronous call, from the default thread pool profile (see [Threading Model](threading-model.md)): 10 threads, then up to 1000 waiting tasks, then up to 20 threads, and then the calling thread runs the task itself.

Each template has its own pool, and stops it when the template is stopped, so create one template and reuse it. To size or bound the pool, give the template your own with `template.setExecutorService(…​)` before the first asynchronous call. The template shuts down this executor as well when it is stopped.

## Fluent interface

The `FluentProducerTemplate` provides a fluent syntax over the regular `ProducerTemplate`.

Here are some examples:

### Set headers and body

This is the most common style with fluent builders to set headers, and message body as show:

_Java-only: using FluentProducerTemplate with headers and body_

```java
Integer result = FluentProducerTemplate.on(context)
    .withHeader("key-1", "value-1")
    .withHeader("key-2", "value-2")
    .withBody("Hello")
    .to("direct:inout")
    .request(Integer.class);
```

### Using a processor

Here we use [Processor](processor.md) to prepare the message to be sent.

_Java-only: using FluentProducerTemplate with a Processor_

```java
Integer result = FluentProducerTemplate.on(context)
    .withProcessor(exchange -> exchange.getIn().setBody("Hello World"))
    .to("direct:exception")
    .request(Integer.class);
```

### Advanced with a template customizer

This is rarely in use, but a `TemplateCustomizer` can be used for advanced use-cases to control various aspects of the `FluentProducerTemplate` such as configuring to use a custom thread pool:

_Java-only: using FluentProducerTemplate with a template customizer_

```java
Object result = FluentProducerTemplate.on(context)
    .withTemplateCustomizer(
        template -> {
            template.setExecutorService(myExecutor);
            template.setMaximumCacheSize(10);
        }
    )
    .withBody("the body")
    .to("direct:start")
    .request();
```

## How do I retrieve the thrown Exception during processing an Exchange?

You have sent an Exchange to Camel, but it fails during processing caused by a thrown Exception. How do I retrieve this Exception?

The `sendBody` and `requestBody` methods (and their variants with headers) return the body **only**. When processing fails, they throw a `CamelExecutionException`:

-   `getCause()` returns the exception that caused the exchange to fail. An EIP such as [Multicast](../components/4.22.x/eips/multicast-eip.md) can wrap it in another exception, so use `ObjectHelper.getException(MyException.class, e)` to find it in the cause chain.
    
-   `getExchange()` returns the failed exchange.
    

_Java-only: catching the exception thrown by requestBody_

```java
try {
    template.requestBody("direct:input", "Hello Paris");
} catch (CamelExecutionException e) {
    IllegalArgumentException cause = ObjectHelper.getException(IllegalArgumentException.class, e);
}
```

The `send` and `request` methods that take an `Exchange` or a `Processor` do not throw. They return the exchange: test if it has failed and get the caused exception from it. This is illustrated in the code sample:

_Java-only: retrieving a thrown exception from the returned Exchange_

```java
@Test
public void testOk() {
    int result = (Integer) template.sendBody("direct:input", ExchangePattern.InOut, "Hello London");
    assertEquals(1, result);
}

@Test
public void testFailure() {
    // must create an exchange to get the result as an exchange where we can get the caused exception
    Exchange exchange = getMandatoryEndpoint("direct:input").createExchange(ExchangePattern.InOut);
    exchange.getIn().setBody("Hello Paris");

    Exchange out = template.send("direct:input", exchange);
    assertTrue(out.isFailed(), "Should be failed");
    assertInstanceOf(IllegalArgumentException.class, out.getException());
    assertEquals("Forced exception", out.getException().getMessage());
}

protected RouteBuilder createRouteBuilder() throws Exception {
    return new RouteBuilder() {
        public void configure() throws Exception {
            from("direct:input").bean(new ExceptionBean());
        }
    };
}

public static class ExceptionBean {
    public int doSomething(String request) throws Exception {
        if (request.equals("Hello London")) {
            return 1;
        } else {
            throw new IllegalArgumentException("Forced exception");
        }
    }
}
```

## Configuring default cache size

You can configure globally the default cache size for both `ProducerTemplate` and `ConsumerTemplate` which will be created or dependency inject by `CamelContext`.

This can be done on the `CamelContext` as a global option as shown in the following Java code:

_Java-only: configuring cache size via CamelContext global options_

```java
getCamelContext().getGlobalOptions().put(Exchange.MAXIMUM_CACHE_POOL_SIZE, "50");
```

Or in `application.properties`:

```properties
camel.main.producerTemplateCacheSize = 50
```

The default maximum cache size is 1000.

## Reusing ProducerTemplate

When you use a `ProducerTemplate` you should ideally reuse the template for the duration of the lifecycle of your Camel application.

A common reason is creating a new `ProducerTemplate` inside a `Processor` or [bean method invocation](bean-integration.md).

You are not meant to create a `ProducerTemplate` for each message invocation; you are meant to create a single instance on startup and keep it around.

When you have finished using the `ProducerTemplate` you should call the `stop()` method to close down all the resources it has been using.

If you fail to do so then the Camel application can create more and more resources (threads etc.)

It’s better to either explicitly create one on startup and inject the `ProducerTemplate` into your `Processor` or bean, for the template to be reused.

## See Also

See [ConsumerTemplate](consumertemplate.md)