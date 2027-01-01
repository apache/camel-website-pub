# Composed Message Processor

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An order has many items, and each item needs other steps. A composed message processor splits the message, sends each part to where it belongs, and makes one message of the answers. It is the [Composed Message Processor](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DistributionAggregate.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A new order is split, a router sends each item to the widget or the gadget inventory, and an aggregator makes one validated order of the answers](_images/eip/DistributionAggregate.gif)

In Camel, a [Split](split-eip.md) with an aggregation strategy does all of this.

## Example

The body is a list of items. The widgets and the gadgets have different services. At the end, there is a list with all the answers:

**Java**

```java
from("direct:order")
    .split(body(), new GroupedBodyAggregationStrategy())
        .choice()
            .when(simple("${body} startsWith 'widget'"))
                .to("direct:widgetInventory")
            .otherwise()
                .to("direct:gadgetInventory")
        .end()
    .end()
    .to("direct:validatedOrder");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:order"/>
    <split aggregationStrategy="toList">
      <simple>${body}</simple>
      <choice>
        <when>
          <simple>${body} startsWith 'widget'</simple>
          <to uri="direct:widgetInventory"/>
        </when>
        <otherwise>
          <to uri="direct:gadgetInventory"/>
        </otherwise>
      </choice>
    </split>
    <to uri="direct:validatedOrder"/>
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
        - split:
            aggregationStrategy: toList
            expression:
              simple:
                expression: "${body}"
            steps:
              - choice:
                  when:
                    - expression:
                        simple:
                          expression: "${body} startsWith 'widget'"
                      steps:
                        - to:
                            uri: direct:widgetInventory
                  otherwise:
                    steps:
                      - to:
                          uri: direct:gadgetInventory
        - to:
            uri: direct:validatedOrder
```

The route above, drawn by Camel:

![Diagram: from direct:order to a split, with a choice in it that sends an item to the widget or the gadget inventory, and then to direct:validatedOrder](_images/eip/route-composed-message-processor.png)

-   The [Choice](choice-eip.md) is the router. When all items take the same steps, leave it out.
    
-   `GroupedBodyAggregationStrategy` makes a list. For another result, such as one JSON document, write your own [aggregation strategy](aggregate-eip.md).
    
-   To ask the services at the same time, set `parallelProcessing` of the Split.
    

## See Also

-   [Split](split-eip.md), for all its options, and what happens when a part fails
    
-   [Scatter-Gather](scatter-gather.md), to send the same message to many services, and join the answers
    
-   [Aggregate](aggregate-eip.md), to join messages that come one after the other