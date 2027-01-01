# Message Dispatcher

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Message Dispatcher](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageDispatcher.html) from the [EIP patterns](enterprise-integration-patterns.md) book.

![A sender sends messages 1, 2 and 3 to a receiver, where a message dispatcher gives each message to another performer](_images/eip/MessageDispatcher.gif)

In Apache Camel, the Message Dispatcher can be achieved in different ways such as:

-   You can use a component like [JMS](../jms-component.md) with selectors to implement a [Selective Consumer](selective-consumer.md) as the Message Dispatcher implementation.
    
-   Or you can use a [Message Endpoint](messaging-concepts.md#_message_endpoint) as the Message Dispatcher itself, or combine this with the [Content-Based Router](choice-eip.md) as the Message Dispatcher.