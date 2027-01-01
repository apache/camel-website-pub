# Selective Consumer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Selective Consumer](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageSelector.html) from the [EIP patterns](enterprise-integration-patterns.md) book.

How can a message consumer select which messages it wishes to receive?

![A producer sends messages with different selection values, and the selective consumer of the receiver takes only the one with the value it wants](_images/eip/MessageSelectorSolution.gif)

Make the consumer a Selective Consumer, one that filteres the messages delivered by its channel so that it only receives the ones that match its criteria.

## Using Selecting Consumer

In Camel, the Selective Consumer EIP is implemented in two ways:

-   Using [Components](../../4.22.x/index.md) which supports message selecting.
    
-   Using the [Filter](filter-eip.md) EIP as message selecting.
    

### Selective Consumer using Components

The first solution is to provide a Message Selector to the underlying URIs when creating your consumer. For example, when using [JMS](../../4.22.x/jms-component.md), you can specify a JMS selector parameter so that the message broker will only deliver messages matching your criteria.

**Java**

```java
from("jms:queue:hello?selector=color='red'")
  .to("bean:red");
```

**XML**

```xml
<route>
  <from uri="jms:queue:hello?selector=color='red'"/>
  <to uri="bean:red"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms
      parameters:
        destinationType: queue
        destinationName: hello
        selector: color='red'
      steps:
        - to:
            uri: bean
            parameters:
              beanName: red
```

### Selective Consumer using Filter EIP

The other approach is to use a [Message Filter](filter-eip.md) which is applied; if the filter matches the message, your "consumer" is invoked as shown in the following example:

**Java**

```java
from("seda:colors")
    .filter(simple("${header.color} == 'red'"))
        .to("bean:red");
```

**XML**

```xml
<route>
    <from uri="seda:colors"/>
    <filter>
        <simple>${header.color} == 'red'</simple>
        <to uri="bean:red"/>
    </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:colors
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.color} == 'red'"
            steps:
              - to:
                  uri: bean:red
```