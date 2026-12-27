# POJO producing

There are two different ways to send messages to any Camel [Endpoint](endpoint.md) from a POJO:

-   Inject a `ProducerTemplate` with `@Produce` or `@EndpointInject`
    
-   Hide the Camel API behind an interface of your own
    

## Using @Produce

To allow sending of messages from POJOs you can use the `@Produce` annotation. This will inject a `org.apache.camel.ProducerTemplate` so that the bean can send messages.

> **Important**
> The `@Produce` POJO annotations are not part of any Camel routes, and you cannot use [errorHandler](error-handler.md) or [onException](exception-clause.md) with this.

For example to send a message to the foo queue on ActiveMQ:

```java
public class Foo {

  @Produce("activemq:foo")
  ProducerTemplate producer;

  public void doSomething() {
    if (whatever) {
      producer.sendBody("<hello>world!</hello>");
    }
  }
}
```

The downside of this is that your code is now dependent on a Camel API, the `ProducerTemplate`. The next section describes how to remove this dependency.

> **Tip**
> See [POJO Consuming](pojo-consuming.md) for how to use a property on the bean as endpoint configuration, e.g., using the `property` attribute on `@Produce` or `@EndpointInject`.

## Hiding the Camel APIs From Your Code

You can hide Camel APIs from your application code. You can add the `@Produce` annotation to an injection point (a field or property setter) using some interface you use in your business logic. Example:

```java
public interface MyListener {

    // request/reply (InOut), which is the default
    String sayHello(String name);
}

public class MyBean {
    @Produce("activemq:foo")
    protected MyListener producer;

    public void doSomething() {
        // lets send a message and get a response back
        String response = producer.sayHello("James");
    }
}
```

Here Camel will automatically inject a smart client side proxy at the `@Produce` annotation - an instance of the `MyListener` interface.

When we invoke methods on this interface the method call is turned into an object and is sent to the endpoint; in this case the ActiveMQ endpoint to queue **`foo`**. The methods of the proxy use [Request Reply](../components/4.22.x/eips/requestReply-eip.md) (InOut) messaging by default, and the return value of the method is the reply.

> **Important**
> A `void` method is also InOut by default, so with JMS it waits for a reply. Annotate the method (or the interface) with `@InOnly` to use [Event Message](../components/4.22.x/eips/event-message.md) (InOnly) messaging instead.

```java
public interface MyListener {

    // one-way (InOnly) because of the annotation
    @InOnly
    void sayHello(String name);

}
```

See [Using Exchange Pattern Annotations](using-exchange-pattern-annotations.md) for more.

To create such a proxy without the annotation, for example in a Spring `@Bean` method, use `ProxyBuilder`:

```java
MyListener listener = new ProxyBuilder(camelContext).endpoint("activemq:foo").build(MyListener.class);
```

## See Also

-   [POJO Consuming](pojo-consuming.md)