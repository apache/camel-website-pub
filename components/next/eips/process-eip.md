# Process

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Processor](http://javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Processor.html) is used for processing message [Exchanges](../../../manual/exchange.md).

The processor is a core Camel concept that represents a node capable of using, creating, or modifying an incoming exchange. During routing, exchanges flow from one processor to another; as such, you can think of a route as a graph having specialized processors as the nodes, and lines that connect the output of one processor to the input of another. Processors could be implementations of EIPs, producers for specific components, or your own custom creation. The figure below shows the flow between processors.

![The consumer gives the message to the first processor, and the out of each processor is the in of the next; after the last one the message is returned to the consumer for InOut, and thrown away for InOnly](_images/eip/message_flow_in_route.png)

A route first starts with a consumer (think `from` in the DSL) that populates the initial exchange. At each processor step, the out message from the previous step is the in message of the next. In many cases, processors don’t set an out message, so in this case the in message is reused. At the end of a route, the [Message Exchange Pattern](../../../manual/exchange-pattern.md) (MEP) of the exchange determines whether a reply needs to be sent back to the caller of the route. If the MEP is `InOnly`, no reply will be sent back. If it’s `InOut`, Camel will take the out message from the last step and return it.

## Processor API

The `Processor` interface is a central API in Camel. Its API is purposely designed to be both straightforward and flexible in the form of a single functional method:

_Java-only: the Processor interface_

```java
@FunctionalInterface
public interface Processor {

    /**
     * Processes the message exchange
     *
     * @param  exchange  the message exchange
     * @throws Exception if an internal processing error has occurred.
     */
    void process(Exchange exchange) throws Exception;
}
```

The `Processor` is used heavily internally in Camel, such as the base for all implementations of the [EIP patterns](enterprise-integration-patterns.md).

### Using a processor in a route

Once you have written a class which implements `Processor` like this:

_Java-only: implementing a custom Processor class_

```java
public class MyProcessor implements Processor {
  public void process(Exchange exchange) throws Exception {
    // do something...
  }
}
```

Then in Camel you can call this processor:

**Java**

```java
from("activemq:myQueue")
  .process(new MyProcessor());
```

**XML**

```xml
<camel>
  <bean name="myProcessor" type="com.foo.MyProcessor"/>
  <route>
    <from uri="activemq:myQueue"/>
    <process ref="myProcessor"/>
  </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:myQueue
      steps:
        - process:
            ref: myProcessor
- beans:
    - name: myProcessor
      type: com.foo.MyProcessor
```

You can also call a processor by its bean id, if the processor has been enlisted in the [Registry](../../../manual/registry.md), such as with the id `myProcessor`:

**Java**

```java
from("activemq:myQueue")
  .process("myProcessor");
```

**XML**

And in XML you can refer to the fully qualified class name via `#class:` syntax:

```xml
<route>
  <from uri="activemq:myQueue"/>
  <process ref="#class:com.foo.MyProcessor"/>
</route>
```

Or you can create the processor with a `<bean>`:

```xml
<camel>
  <bean name="myProcessor" type="com.foo.MyProcessor"/>

  <route>
    <from uri="activemq:myQueue"/>
    <process ref="myProcessor"/>
  </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:myQueue
      steps:
        - process:
            ref: "#class:com.foo.MyProcessor"
```

### Why use `process` when you can use `to` instead?

The process can be used in routes as an anonymous inner class such:

_Java-only: using an anonymous inner class as a Processor_

```java
    from("activemq:myQueue").process(new Processor() {
        public void process(Exchange exchange) throws Exception {
            String payload = exchange.getMessage().getBody(String.class);
            // do something with the payload and/or exchange here
           exchange.getMessage().setBody("Changed body");
       }
    }).to("activemq:myOtherQueue");
```

This is usable for quickly whirling up some code. If the code in the inner class gets a bit more complicated, it is advised to refactor into a separate class.

## Options

The Process eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **ref** | **Required** Reference to the Processor to lookup in the registry to use. Can use prefixes such as #bean:, #class:, or #type: to control how the processor is obtained. |  | String |

## Message Body

The message body at each side of the Process EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | What the processor sets. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).