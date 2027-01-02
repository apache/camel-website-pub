# Dynamic Router Control

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Add, change and remove the receivers of the [Dynamic Router](dynamic-router-component.md) component, while your application runs.

   
| Action | What it does | The body is then | It fails when |
| --- | --- | --- | --- |
| `subscribe` | Adds a receiver to a channel | The ID | The channel has this ID already |
| `update` | Changes a receiver | The ID | The channel does not have this ID |
| `unsubscribe` | Removes a receiver | `true` | The channel does not have this ID |
| `list` | Shows the receivers of a channel | A text with all receivers, or `[]` | Never |
| `statistics` | Shows how many messages each receiver got | A text with the numbers, or `[]` | Never |

-   **Category**: Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.4
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/dynamic-router.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dynamic-router</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dynamic-router-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-dynamic-router` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

On Friday afternoon, the orders go to a queue for Monday, and on Monday morning this stops again:

**Java**

```java
from("quartz:friday?cron=0 0 16 ? * FRI")
    .to("dynamic-router-control:subscribe?subscribeChannel=orders"
        + "&subscriptionId=weekend&destinationUri=seda:monday"
        + "&priority=1&predicate=true");

from("quartz:monday?cron=0 0 8 ? * MON")
    .to("dynamic-router-control:unsubscribe?subscribeChannel=orders"
        + "&subscriptionId=weekend");
```

**XML**

```xml
<routes>
  <route>
    <from uri="quartz:friday?cron=0 0 16 ? * FRI"/>
    <to uri="dynamic-router-control:subscribe?subscribeChannel=orders&amp;
             subscriptionId=weekend&amp;destinationUri=seda:monday&amp;
             priority=1&amp;predicate=true"/>
  </route>
  <route>
    <from uri="quartz:monday?cron=0 0 8 ? * MON"/>
    <to uri="dynamic-router-control:unsubscribe?subscribeChannel=orders&amp;
             subscriptionId=weekend"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:friday
      parameters:
        cron: 0 0 16 ? * FRI
      steps:
        - to:
            uri: dynamic-router-control:subscribe
            parameters:
              subscribeChannel: orders
              subscriptionId: weekend
              destinationUri: seda:monday
              priority: 1
              predicate: true

- route:
    from:
      uri: quartz:monday
      parameters:
        cron: 0 0 8 ? * MON
      steps:
        - to:
            uri: dynamic-router-control:unsubscribe
            parameters:
              subscribeChannel: orders
              subscriptionId: weekend
```

When there is nothing to remove, `unsubscribe` fails, such as on the first Monday when the application did not run on Friday.

 
| Option | What it is |
| --- | --- |
| `subscribeChannel` | The name after `dynamic-router:` in the route that sends |
| `subscriptionId` | A name for this receiver. It must be different from the others of the channel. Without it, `subscribe` makes one, and you find it in the body |
| `destinationUri` | Where the messages go. It can be every endpoint of this application that can receive |
| `priority` | The router looks at the lowest number first. Required |
| `predicate` | The condition, such as `${header.country} == 'DK'`. `true` takes everything |
| `expressionLanguage` | The language of the condition. The default is `simple` |
> **Note**
> Use `to` and not `toD` when the address has a condition. `toD` takes the options from the message, and a condition from there is refused, see [Who Chooses the Condition](#_who_chooses_the_condition).

## Change or Remove

`update` needs all options again, also those that stay the same. `unsubscribe` only needs the channel and the ID:

**Java**

```java
from("direct:change")
    .to("dynamic-router-control:update?subscribeChannel=orders"
        + "&subscriptionId=denmark&destinationUri=direct:denmark"
        + "&priority=10&predicate=${header.country} in 'DK,SE'");

from("direct:remove")
    .to("dynamic-router-control:unsubscribe?subscribeChannel=orders"
        + "&subscriptionId=denmark");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:change"/>
    <to uri="dynamic-router-control:update?subscribeChannel=orders&amp;
             subscriptionId=denmark&amp;destinationUri=direct:denmark&amp;
             priority=10&amp;predicate=${header.country} in 'DK,SE'"/>
  </route>
  <route>
    <from uri="direct:remove"/>
    <to uri="dynamic-router-control:unsubscribe?subscribeChannel=orders&amp;
             subscriptionId=denmark"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:change
      steps:
        - to:
            uri: dynamic-router-control:update
            parameters:
              subscribeChannel: orders
              subscriptionId: denmark
              destinationUri: direct:denmark
              priority: 10
              predicate: "${header.country} in 'DK,SE'"

- route:
    from:
      uri: direct:remove
      steps:
        - to:
            uri: dynamic-router-control:unsubscribe
            parameters:
              subscribeChannel: orders
              subscriptionId: denmark
```

## Values from the Message

Each option has a header that wins over it. This adds a receiver for a country, with a condition that is a bean:

**Java**

```java
from("direct:join")
    .setHeader("CamelDynamicRouterSubscriptionId", simple("${body}"))
    .setHeader("CamelDynamicRouterDestinationUri", simple("seda:${body}"))
    .setHeader("CamelDynamicRouterPredicateBean", simple("${body}"))
    .to("dynamic-router-control:subscribe?subscribeChannel=orders"
        + "&priority=10")
    .removeHeaders("CamelDynamicRouter*");
```

**XML**

```xml
<route>
  <from uri="direct:join"/>
  <setHeader name="CamelDynamicRouterSubscriptionId">
    <simple>${body}</simple>
  </setHeader>
  <setHeader name="CamelDynamicRouterDestinationUri">
    <simple>seda:${body}</simple>
  </setHeader>
  <setHeader name="CamelDynamicRouterPredicateBean">
    <simple>${body}</simple>
  </setHeader>
  <to uri="dynamic-router-control:subscribe?subscribeChannel=orders&amp;
           priority=10"/>
  <removeHeaders pattern="CamelDynamicRouter*"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:join
      steps:
        - setHeader:
            name: CamelDynamicRouterSubscriptionId
            expression:
              simple:
                expression: "${body}"
        - setHeader:
            name: CamelDynamicRouterDestinationUri
            expression:
              simple:
                expression: "seda:${body}"
        - setHeader:
            name: CamelDynamicRouterPredicateBean
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: dynamic-router-control:subscribe
            parameters:
              subscribeChannel: orders
              priority: 10
        - removeHeaders:
            pattern: "CamelDynamicRouter*"
```

```properties
camel.beans.denmark = #class:org.apache.camel.model.language.SimpleExpression
camel.beans.denmark.expression = ${header.country} == 'DK'
```

With the body `denmark`, this subscribes the receiver `denmark`. The last step removes the headers, so that the next control step does not use them again.

## Let Other Applications Subscribe

Another application sends a message with its subscription, here as JSON through Kafka:

```json
{
  "subscribeChannel": "orders",
  "subscriptionId": "denmark",
  "destinationUri": "kafka:orders-denmark",
  "priority": 10,
  "predicateBean": "denmark"
}
```

**Java**

```java
from("kafka:subscriptions")
    .unmarshal().json(DynamicRouterControlMessage.class)
    .to("dynamic-router-control:subscribe");
```

**XML**

```xml
<route>
  <from uri="kafka:subscriptions"/>
  <unmarshal>
    <json unmarshalType="org.apache.camel.component.dynamicrouter.control.DynamicRouterControlMessage"/>
  </unmarshal>
  <to uri="dynamic-router-control:subscribe"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:subscriptions
      steps:
        - unmarshal:
            json:
              unmarshalType: org.apache.camel.component.dynamicrouter.control.DynamicRouterControlMessage
        - to:
            uri: dynamic-router-control:subscribe
```

-   The bean `denmark` is in the application with the router, as shown above
    
-   `kafka:orders-denmark` is an address that both applications can reach. Limit what others can choose with [`allowedSchemes`](dynamic-router-component.md#_receivers_in_other_applications)
    
-   To remove a receiver, send the channel and the ID to `dynamic-router-control:unsubscribe` in the same way
    

In Java code, a builder makes this message:

_Java-only: a subscription from code_

```java
var message = DynamicRouterControlMessage.newBuilder()
    .subscribeChannel("orders")
    .subscriptionId("denmark")
    .destinationUri("direct:denmark")
    .priority(10)
    .predicateBean("denmark")
    .build();
producerTemplate.sendBody("dynamic-router-control:subscribe", message);
```

## Who Chooses the Condition

  
| The condition is | Who chooses it | How |
| --- | --- | --- |
| A bean: `predicateBean` | You write the conditions, and the message picks one by its name | Always possible |
| `predicate` in the address | You. It is the same for all who subscribe with this address | Always possible |
| `predicate` in the message | The one who sends the message, also the language | Only with `allowPredicateFromMessage=true` |
> **Warning**
> With `allowPredicateFromMessage=true`, the sender of a subscription decides what code runs in your application, for each message of the channel. Only use it when nobody else can send to this address. Without it, such a message fails with an `IllegalArgumentException`.

## When It Does Not Work

 
| What you see | What to do |
| --- | --- |
| `A subscription with ID ... already exists` | Use `update`, or another ID |
| `No subscription with ID ... exists on channel` | Check the ID and the channel with `list` |
| `The subscribe channel is required` | Set `subscribeChannel`, or its header |
| `... cannot be taken from a control message` | See [Who Chooses the Condition](#_who_chooses_the_condition) |
| No error, but the receiver gets nothing | Another receiver with a lower `priority` number takes the message. Use `recipientMode=allMatch`, or change the numbers |

## The exact rules

The rest of the page is for looking up.

## The Dynamic Rule Base

To determine if an exchange is suitable for any of the participants, all predicates for the participants that are subscribed to the channel are evaluated until the first result of "true" is found, by default. If the Dynamic Router is configured with the `recipientMode` set to `allMatch`, then all recipients with matching predicates will be selected. The exchange will be routed to the corresponding endpoint(s). The rule base contains a default filter registered at the least priority (which is the highest integer number). Like the "default" case of a switch statement in Java, any message that is not appropriate for any registered participants will be processed by this filter. The filter logs information about the dropped message at **debug** level, by default. To turn the level up to **warn**, include `warnDroppedMessage=true` in the component URI.

Rules are registered in a channel, and they are logically separate from rules in another channel. Subscription IDs must be unique within a channel, although multiple subscriptions of the same name may coexist in a dynamic router instance if they are in separate channels.

The Dynamic Router employs the use of [Predicate](../../manual/predicate.md) as rules. Any valid predicate may be used to determine the suitability of exchanges for a participating recipient, whether they are simple or compound predicates. Although it is advised to view the complete documentation, an example simple predicate might look like the following:

Example simple predicate

```java
// The "messageType" must be "payment"
Predicate msgType = header("messageType").isEqualTo("payment");
```

## JMX Control and Monitoring Operations

The control service is an MBean, so you can do the same with a [JMX](../../manual/jmx.md) tool:

  
| Operation | What it does | Parameters, in this order |
| --- | --- | --- |
| `subscribeWithPredicateExpression` | Adds or changes a receiver, with a condition as text | Channel, ID, destination URI, priority, condition, language, update |
| `subscribeWithPredicateBean` | The same, with the name of a bean | Channel, ID, destination URI, priority, name of the bean, update |
| `subscribeWithPredicateInstance` | The same, with a `Predicate` object | Channel, ID, destination URI, priority, object, update |
| `removeSubscription` | Removes a receiver | Channel, ID |
| Attribute `SubscriptionsMap` | Shows the receivers of all channels | None |
| Attribute `SubscriptionsStatisticsMap` | Shows how many messages each receiver got | None |

`update` is `false` to add a receiver, and `true` to change one. The same errors as above come as an `IllegalArgumentException`.

## URI format

```
dynamic-router-control:controlAction[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Dynamic Router Control endpoint is configured using URI syntax:

```
dynamic-router-control:controlAction
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **controlAction** (producer) | 
**Required** The control action to perform: subscribe adds a subscription, update replaces the subscription with the same subscriptionId, unsubscribe removes a subscription, list returns the subscriptions of a channel, and statistics returns their routing statistics. The CamelDynamicRouterControlAction header overrides it.

Enum values:

-   subscribe
    
-   unsubscribe
    
-   update
    
-   list
    
-   statistics
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **destinationUri** (control) | The endpoint URI that the Dynamic Router sends the exchanges that match the predicate of the subscription to. The CamelDynamicRouterDestinationUri header overrides it. |  | String |
| **expressionLanguage** (control) | The name of the language that compiles the predicate expression, such as simple or groovy. | simple | String |
| **predicate** (control) | The predicate expression of the subscription, in the language of expressionLanguage, which the Dynamic Router evaluates against each exchange on the channel. Without a predicate, predicateBean and the CamelDynamicRouterPredicateBean header, the message body must be the Predicate. |  | String |
| **predicateBean** (control) | The name of a Predicate bean in the registry to use as the predicate of the subscription. It takes precedence over the predicate option. The CamelDynamicRouterPredicateBean header overrides it. |  | Predicate |
| **priority** (control) | The priority of the subscription, required for subscribe and update. The Dynamic Router evaluates the subscriptions of a channel in order of priority, the lowest number first (and by subscriptionId for the same priority), so with recipientMode firstMatch the matching subscription with the lowest number gets the exchange. The CamelDynamicRouterPriority header overrides it. |  | Integer |
| **subscribeChannel** (control) | The channel of the subscription, which is the channel of the dynamic-router endpoint that routes to it. For list and statistics, the channel whose subscriptions to return. For unsubscribe, when not set, the subscription is looked up on all channels. The CamelDynamicRouterSubscribeChannel header overrides it. |  | String |
| **subscriptionId** (control) | The ID of the subscription to add, update or remove, unique within its channel. Subscribe and update return it as the message body. When subscribe has no ID, a unique ID is generated; update and unsubscribe need it. The CamelDynamicRouterSubscriptionId header overrides it. |  | String |
| **allowPredicateFromMessage** (security) | Whether the subscription predicate, and the language used to compile it, may be taken from the incoming control message. When disabled, the predicate and expressionLanguage configured on this endpoint are used instead. Enabling this lets the sender of a control message choose both the expression language and the expression that the Dynamic Router compiles into a live predicate, so only enable it when control messages come from a trusted source. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.dynamic-router-control.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Dynamic Router Control component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDynamicRouterControlAction** (producer) Constant: [`CONTROL_ACTION_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_ACTION_HEADER) | The control action to perform: subscribe, unsubscribe, update, list or statistics. It overrides the controlAction of the endpoint URI. |  | String |
| **CamelDynamicRouterSubscribeChannel** (producer) Constant: [`CONTROL_SUBSCRIBE_CHANNEL`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_SUBSCRIBE_CHANNEL) | The channel of the subscription, or for list and statistics the channel whose subscriptions to return. It overrides the subscribeChannel option. |  | String |
| **CamelDynamicRouterSubscriptionId** (producer) Constant: [`CONTROL_SUBSCRIPTION_ID`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_SUBSCRIPTION_ID) | The ID of the subscription to add, update or remove. It overrides the subscriptionId option. |  | String |
| **CamelDynamicRouterDestinationUri** (producer) Constant: [`CONTROL_DESTINATION_URI`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_DESTINATION_URI) | The endpoint URI that the Dynamic Router sends the exchanges that match the predicate of the subscription to. It overrides the destinationUri option. |  | String |
| **CamelDynamicRouterPriority** (producer) Constant: [`CONTROL_PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_PRIORITY) | The priority of the subscription, where the lowest number is evaluated first. It overrides the priority option. |  | String |
| **CamelDynamicRouterPredicate** (producer) Constant: [`CONTROL_PREDICATE`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_PREDICATE) | The predicate expression of the subscription. It is rejected unless the endpoint has allowPredicateFromMessage enabled. |  | String |
| **CamelDynamicRouterPredicateBean** (producer) Constant: [`CONTROL_PREDICATE_BEAN`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_PREDICATE_BEAN) | The name of a Predicate bean in the registry to use as the predicate of the subscription. It takes precedence over a predicate expression. |  | String |
| **CamelDynamicRouterExpressionLanguage** (producer) Constant: [`CONTROL_EXPRESSION_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-dynamic-router/latest/org/apache/camel/component/dynamicrouter/control/DynamicRouterControlConstants.html#CONTROL_EXPRESSION_LANGUAGE) | The name of the language of the predicate expression. It is rejected unless the endpoint has allowPredicateFromMessage enabled. |  | String |

## Message Body

The message body at each side of the Dynamic Router Control component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | A DynamicRouterControlMessage, or the subscription in the options or the headers. For subscribe and update without a predicate or a predicateBean, the body must be the Predicate. |
| **Producer output** | `unknown` | 
By the action: the id of the subscription for subscribe and update, true when unsubscribe removed it, and the subscriptions or their statistics as text for list and statistics. The CamelDynamicRouterControlAction header overrides the action.

-   With `controlAction=subscribe`: `text` (`java.lang.String`)
    
-   With `controlAction=update`: `text` (`java.lang.String`)
    
-   With `controlAction=unsubscribe`: `value` (`java.lang.Boolean`)
    
-   With `controlAction=list`: `text` (`java.lang.String`)
    
-   With `controlAction=statistics`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).